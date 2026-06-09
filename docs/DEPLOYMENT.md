# Deployment — Life Concepts Lab v1.4.1 Final Polish

## Direct GitHub Pages upload

1. Extract `life-concepts-lab-v1_4_1-final-polish.zip`.
2. Upload the extracted folder contents to your GitHub Pages branch or static hosting folder.
3. Keep `index.html` at the deployed folder root.
4. Open the GitHub Pages URL.

## Full STEM suite linking

The cross-lab links assume sibling folders for Math, Physics, Chemistry, and Biology. If your folder names differ, edit `SUBJECT_LAB_URLS` inside `index.html`.

## Offline behavior

The lab includes a small manifest and service worker. The service worker cache name is versioned as `life-concepts-lab-v1-4-1-final-polish` so browsers replace older v1.4 cache entries.
