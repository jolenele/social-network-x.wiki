### Screen shot showing history of commits

> <img width="980" alt="Description 1" src="https://github.com/user-attachments/assets/413eeed7-eedb-4581-8afb-edff4c86df65" />

---
### 5 screenshots taken over time showing the changes in your Issue board as work was done on the project.
---
### List each major code file and describe its function.
### Major Code Files

Below is a list of the major files and folders in our repository, with a description of their purpose:

| File | Function / Purpose |
|------|------------------|
| `app/page.tsx` | **Home Page** — Landing page of the app; introduces features and provides navigation. |
| `app/gallery/page.tsx` | **Gallery Page** — Displays user photos imported from Google Photos. |
| `app/editor/page.tsx` | **Editor Page** — Allows users to preview hairstyles/colors on uploaded photos. |
| `app/try_it_now/page.tsx` | **Try it Now Page** — Allows users to login. |
| `app/components/Navbar.tsx` | Handles navigation bar. |
| `app/components/AuthAwareEditor.tsx` | Editor component that is aware of the authenticated user; manages editing and previews. |
| `app/components/AuthAwareGallery.tsx` | Gallery component that shows only the photos of the authenticated user. |
| `app/components/AuthButton.tsx` | Button component that handles authentication state (login/logout). |
| `app/components/GooglePhotosPickerNew.tsx` | Updated version of Google Photos picker; removes dedicated window for generated images. |
| `app/components/ImageComp.tsx` | Displays individual images in gallery or editor; minor UI fixes applied. |
| `app/components/VisionResults.tsx` | Displays results from Google Vision API processing for user images. |



