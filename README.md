# scoop-tinta

Scoop bucket for [Tinta](https://github.com/h4ck4life/tinta), a lean keyboard-first native text editor.

```powershell
scoop bucket add tinta https://github.com/h4ck4life/scoop-tinta
scoop install tinta/tinta-editor
```

The Scoop manifest is named `tinta-editor` to avoid colliding with the unrelated `tinta` app in Scoop's Extras bucket; the installed command is still `tinta`.

Supports Windows x64 and Windows ARM64. Builds are currently unsigned; if SmartScreen warns, choose **More info** → **Run anyway**.
