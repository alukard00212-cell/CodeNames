# Icons

Optional 96x96 language icons.

The app looks for each language in this order:

1. `Data/<code>.png` (recommended; works on Android)
2. `Data/<code>.ico`, `.jpg`, `.jpeg`, `.webp`
3. `Data/Icons/<code>.*`
4. The built-in canvas flag fallback

Example files for English and Persian are bundled as `en.png`/`en.ico`
and `fa.png`/`fa.ico` in `Data/`. Replace them with your own 96x96 art,
or add a matching file for another language code.

PNG is preferred at runtime because Kivy's Android image loader does not
read `.ico` files. The `.ico` copies are kept as desktop-ready examples.

Images are bundled into the APK, so keep them small and square.
