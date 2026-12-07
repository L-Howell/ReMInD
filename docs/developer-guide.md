# ReMInD developer guide

## Project structure
```
ReMInD/
├── src/
│   ├── remind.py                  # The window and the program's entry point
│   ├── readme_io.py               # Reads and writes the ReadMe.txt format
│   ├── theme.py                   # Colours and fonts of the window
│   ├── help_text.py               # Text of the Help window
│   ├── version.py                 # The version number (the only place it is written)
│   ├── metadata_extractors/
│   │   ├── czi_metadata.py         # Zeiss CZI metadata extraction
│   │   ├── lif_metadata.py         # Leica LIF metadata extraction
│   │   ├── nd2_metadata.py         # Nikon ND2 metadata extraction
│   │   ├── oir_metadata.py         # Olympus/Evident OIR metadata extraction
│   │   ├── ome_tiff_metadata.py    # OME-TIFF metadata extraction
│   │   ├── field_mapping.py        # Turns extracted metadata into form field values
│   │   └── _common.py              # Shared helpers (combining images, term lookup)
├── tests/                         # Automated tests, with vendor files in tests/data
├── build_scripts/                 # build.bat and the build requirements
├── assets/                        # Source drawings of the icon
├── tools/                         # Developer utilities (inspect_oir.py)
├── docs/                          # Documentation
└── templates/                     # Example template and example ReadMe
```

## Set up a development environment

### Prerequisites
- Python 3.12+
- Git

### Installation
```bash
git clone https://github.com/L-Howell/ReMInD.git
cd ReMInD
pip install -r requirements.txt
```

### Run from source
```bash
python src/remind.py
```

## Architecture

### Main components

#### RemindApp class
The window and the action behind each button. Its main methods:

- `build_toolbar()` and `build_form()` create the toolbar and the form.
- `load_image_file()` reads an image file and fills the form from it.
- `load_readme_file()` and `load_template()` load a ReadMe.txt, JSON export or template.
- `generate_readme()` saves a ReadMe.txt.
- `export_as_json()` saves a JSON export.

#### Metadata extractors
- **czi_metadata.py** reads Zeiss CZI files with the `czifile` library.
- **lif_metadata.py** reads Leica LIF files with the `liffile` library.
- **nd2_metadata.py** reads Nikon ND2 files with the `nd2` library.
- **oir_metadata.py** reads Olympus/Evident OIR files with the `oirfile` library.
- **ome_tiff_metadata.py** reads OME-TIFF files with the `tifffile` library.
- **field_mapping.py**: `metadata_to_form_fields()` turns an extractor's output into form field values.
- **_common.py**: shared helpers. `combine_image_metadata()` describes a file that holds several images, `parse_xml()` reads vendor XML, and `immersion_term()` and `imaging_mode_term()` translate file values into the form's terms.

#### readme_io.py
The ReadMe.txt and JSON file formats, with no GUI code. `format_readme()` builds
the file text and `parse_readme()` reads it back. `format_json()` and `parse_json()`
do the same for the JSON export.

#### ToolTip class
Shows help text while the pointer is over a widget: `ToolTip(widget, "Help text")`.

### How the main features work

#### Window layout
- `build_toolbar()` creates the action buttons and status line, fixed at the top.
- `setup_scrollable_window()` creates a canvas that holds the form and scrolls
  vertically.
- `build_form()` creates one card (bordered panel) per section. `SECTION_HEADINGS`
  maps the first field of each section to its heading.
- `arrange_cards()` places the cards in two columns as listed in `CARD_PLACES`, or in
  one column when the form area is narrower than `TWO_COLUMN_WIDTH`.

`HintEntry` is a text field that shows a grey example while it is empty. Its `get()`
returns `""` while the example is shown, so examples are never saved. The example is
the part of the field's tooltip from "e.g." onwards, so keep that marker in tooltips.

#### Theme
`src/theme.py` holds the colours in one dictionary, `COLOURS`, with a `"dark"`
and a `"light"` set. To change how the program looks, edit the hex values
there. `apply_theme()` styles every ttk widget from them on top of Tk's
built-in "clam" theme, so there is no theme package and no image files.
The text boxes and the canvas are not ttk widgets. `toggle_dark_mode()`
colours them from the same dictionary.

#### Metadata extraction
Each supported file extension has one entry in `IMAGE_READERS` in `remind.py`:
the format name and a function that returns one metadata dict per image in
the file.

```python
def _read_czi(path):
    from metadata_extractors.czi_metadata import extract_czi_metadata
    return [extract_czi_metadata(path)]

IMAGE_READERS = {
    ".czi": ("CZI", _read_czi),
    ".lif": ("LIF", _read_lif),
    ...
}
```

Each reader imports its library inside the function. The program therefore
starts without loading any of them, and a library that fails to load only
stops its own format from being read (the user sees the error in a message
box). PyInstaller still finds imports written this way.

`load_image_file()` looks up the extension and reads the file. It then:

1. Turns each image's metadata into form field values with
   `metadata_to_form_fields()`, and merges them with `merge_form_fields()`.
2. Combines the per-image metadata with `combine_image_metadata()` and shows
   the result in the metadata panel. The same dict is written to the
   ReadMe.txt and JSON exports.

A LIF project or multi-image OME-TIFF can hold images taken with different
settings. Where the images differ, both functions list every distinct value, for
example `63x/1.40 OIL [14 images]; 10x/0.40 DRY [Overview]`.

The extractors share a vocabulary of metadata keys. `metadata_to_form_fields()`
reads these keys:

| Metadata key | Form field |
|---|---|
| `Document Creation Date` | Date and time |
| `System Name` | Microscope name |
| `Objective Model` | Objective |
| `Objective Medium` | Immersion |
| `Acquisition Modes` | Imaging mode, or Specialist modality for STED/TIRF/FLIM/SoRa |
| `Channel Names`, `Dye Names`, `Excitation Wavelengths` | Channel info, as `<excitation> (<target>)` per channel |
| `Size Z` | Z-stack (Yes/No) |
| `Size T` | Time series (Yes/No) |

A field is returned only when the file has a value for it (`"N/A"`, `""` and
`None` count as no value), so loading an image never overwrites what the user
typed with a placeholder.

## Add features

### Add a file format

1. **Create an extractor module** that returns a dict with the keys in the table in
   [Metadata extraction](#metadata-extraction):
```python
# src/metadata_extractors/new_metadata.py
def extract_new_metadata(file_path):
    """Extract metadata from NEW format files."""
    return {"System Name": ..., "Objective Model": ..., "Size Z": ...}
```
For a format that can hold several images, return a list with one such dict
per image, each with an `"Image Name"`.

2. **Add it to `IMAGE_READERS`** in `remind.py`:
```python
def _read_new(path):
    from metadata_extractors.new_metadata import extract_new_metadata
    return [extract_new_metadata(path)]

IMAGE_READERS = {
    # ... existing formats ...
    ".new": ("NEW", _read_new),
}
```

3. **Add the extension to the file dialog** in `load_fields_from_image()`:
```python
filetypes = [
    ("Image files", "*.czi *.lif *.nd2 *.oir *.tif *.tiff *.new"),  # Add *.new
    ("All files", "*.*"),
]
```

4. **Add the library** to `requirements.txt` with an exact version, and name the
   format in the messages and tooltips in `remind.py`, in `help_text.py` and in the
   documentation.

5. **Add test files** written by the vendor's software to
   `tests/data/vendor_formats`, and their expected form fields to
   `tests/test_vendor_files.py`. The folder's README gives the four files to acquire.

### Add a form field

1. **Add to the `FORM_FIELDS` list** in `remind.py`:
```python
FORM_FIELDS = [
    # ... existing fields ...
    ("New Field", "", "Help text for new field"),
]
```

The field is saved, loaded and exported with no further code.

2. **For a dropdown, give the options**:
```python
("New Dropdown", ["Option1", "Option2", "Option3"], "Help text"),
```

## Build the executable

Run `build_scripts/build.bat` from the `build_scripts` folder. The executable is
written to `dist/`. The PyInstaller options are written only there, with comments
giving the reason for each. CI runs the same script.

> **With conda, build from an activated environment**, for example after
> `conda activate remind-py312`.
> Activation puts the env's `Library\bin` on `PATH`, which PyInstaller needs to
> find the Tcl/Tk (and other) DLLs. Building from a non-activated interpreter
> produces an `.exe` that fails to launch with
> `ImportError: DLL load failed while importing _tkinter`.

## Test

### Manual test checklist
- [ ] Application launches without errors
- [ ] All form fields accept input
- [ ] Template loading works: a template next to the executable loads automatically, and Clear Form returns to it
- [ ] Metadata extraction for each format (CZI, LIF, ND2, OIR, OME-TIFF)
- [ ] Filename Key: add/clear rows, round-trip through ReadMe.txt and JSON
- [ ] ReadMe.txt generation
- [ ] JSON export
- [ ] File loading and form population
- [ ] Help dialog displays
- [ ] Resizing: form follows the window width, mouse wheel scrolls over any field
- [ ] Dark and light mode, including the title bar and an opened dropdown list
- [ ] Narrow window: cards stack in one column

### Automated tests
```bash
python -m unittest discover -s tests
```

- `tests/test_readme_io.py`: the ReadMe.txt and JSON formats read back what was written.
- `tests/test_field_mapping.py`: which form fields are filled from image metadata, and how several images are combined.
- `tests/test_vendor_files.py`: each extractor fills the expected form fields from real CZI, LIF, ND2 and OIR files in `tests/data/vendor_formats`. A format whose library is not installed is skipped.
- `tests/test_lif.py`: each image in a LIF file is given its own settings.
- `tests/test_nd2.py`: the excitation wavelength comes from the right source in the ND2 acquisition settings, and the order of day and month in its date is worked out.
- `tests/test_ome_tiff.py`: an OME-TIFF image uses the objective it refers to, and pixel sizes are converted to micrometres.
- `tests/test_form.py`: form behaviour (Clear Form, unsaved changes, templates, loading files, examples in empty fields). These open the real window and are skipped where no display is available.

The vendor files cover one software version per format, and there is no OME-TIFF
file. When you change an extractor, also check it by hand with files from other
microscopes and software versions.

## Contributing

### Workflow
1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/new-feature`.
3. Make the change and run the tests.
4. Commit with messages that say what changed and why.
5. Push to your fork and open a pull request.

### Pull requests
- Describe the change and the reason for it.
- Check that the CI run passes.
- Update the documentation and the Help text where behaviour changes.

### Bug reports
Include:
- The ReMInD version.
- The operating system.
- The steps to reproduce the problem.
- The error messages.
- A sample file, if the problem involves one.

## Release a version

1. **Update the version**: change `VERSION` and `RELEASE_DATE` in `src/version.py`,
   following [EffVer](https://jacobtomlinson.dev/effver/) (macro.meso.micro, by the
   effort a user needs to move to the new version). This is the only place the
   version is written. The window title, the ReadMe header and the Help text read
   it from there.
2. **Check**: open a pull request and wait for the CI run to pass (tests, build,
   and the check that the built executable starts).
3. **Test by hand**: run the manual test checklist on the executable from the CI
   run's artifacts.
4. **Merge** to `main`.
5. **Release**: tag that commit with the version and push the tag:
   ```bash
   git tag v4.0.0
   git push origin v4.0.0
   ```
   CI builds and checks the executable again and, because of the tag,
   publishes a GitHub release with `ReMInD.exe` attached and notes generated
   from the commits since the last release. The tag must match `VERSION`,
   or the release step fails.
6. **Announce** the new version to users.

### Continuous integration
`.github/workflows/ci.yml` runs on Windows for every pull request, and again
whenever the pull request is updated. It can also be started by hand from the
Actions tab. It installs the pinned requirements, runs the tests, runs `build_scripts/build.bat`, and then
runs `ReMInD.exe --check check.log`. `--check` imports the library of every
file format and builds the window, then exits with code 1 if anything failed
and writes the reasons to the log file. A windowed program has no console, so
without this a library missing from the build would only show up as a window
that never opens. Pushing a version tag (`v...`) runs it too, with a final
step that publishes the release.

### Pinned versions
`requirements.txt` gives exact versions so that rebuilding later produces
the same program. To update a library, change its version there and let CI
confirm that the tests pass and the build still starts.
