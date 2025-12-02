### Screen shot showing history of commits

> <img width="980" alt="Description 1" src="https://github.com/user-attachments/assets/413eeed7-eedb-4581-8afb-edff4c86df65" />

---
### 5 screenshots taken over time showing the changes in your Issue board as work was done on the project.

**Screenshot 1**

> <img width="980" src="https://github.com/user-attachments/assets/2a044d57-af1b-46d4-973b-3e09d5ea1d57" />

**Screenshot 2**

> <img width="980" src="https://github.com/user-attachments/assets/d9afa59a-6261-4fe7-be40-1b49c006c132" />

**Screenshot 3**

> <img width="980" src="https://github.com/user-attachments/assets/4b4287ba-7839-4523-ae30-80a0a6b3c556" />

**Screenshot 4**

> <img width="980" src="https://github.com/user-attachments/assets/404679cc-d682-41f4-909d-19ecd09f9a4c" />

**Screenshot 5**

> <img width="980" src="https://github.com/user-attachments/assets/df3b43a5-1e06-46c0-aede-40a41c1b7c1e" />

---
### List each major code file and describe its function.

Below is a list of the major files and folders in our repository, with a description of their purpose:

#### Frontend pages
| Major Files and Folders | Function / Purpose |
|------|------------------|
| `app/page.tsx` | **Home Page** — Landing page of the app; introduces features and provides navigation. |
| `app/gallery/page.tsx` | **Gallery Page** — Displays user photos imported from Google Photos. |
| `app/editor/page.tsx` | **Editor Page** — Allows users to preview hairstyles/colors on uploaded photos. |
| `app/try_it_now/page.tsx` | **Try it Now Page** — Lets users log in and start using the app. |

#### Frontend Components / Google API
| Major Files and Folders | Function / Purpose |
|------|------------------|
| `app/components/Navbar.tsx` | Navigation bar for the app. |
| `app/components/AuthAwareEditor.tsx` | Editor component that is aware of the authenticated user; manages editing and previews. |
| `app/components/AuthAwareGallery.tsx` | Gallery component that shows only the photos of the authenticated user. |
| `app/components/AuthButton.tsx` | Button component that handles authentication state (login/logout). |
| `app/components/GooglePhotosPickerNew.tsx` | Updated version of Google Photos picker. |
| `app/components/ImageComp.tsx` | Displays individual images in gallery or editor. |
| `app/components/VisionResults.tsx` | Displays results from Google Vision API processing for user images. |

#### Backend / Firestore
| Major Files and Folders | Function / Purpose |
|------|------------------|
| `server/middleware/auth.ts` | Middleware to check authentication for API routes; ensures only authorized users can access certain endpoints. |
| `server/routes/transformations.ts` | Routes to handle image transformations or processing logic, e.g., passing images to Vision/Gemini APIs before storing results. |
| `server/index.ts` | Main entry point for the Express server; sets up middleware, routes, and starts the server. |

#### Frontend api's / helper files
|------|------------------|
| `app/api/auth/google/route.ts` | Handles Google OAuth authentication flow initiation. |
| `app/api/auth/google/callback/route.ts` | Handles Google OAuth callback and token exchange. |
| `app/api/auth/logout/route.ts` | Handles user logout functionality. |
| `app/api/auth/me/route.ts` | Returns current authenticated user information. |
| `app/api/auth/diagnostics/route.ts` | Provides diagnostic information for authentication system. |
| `app/api/gemini/generate/route.ts` | Handles Gemini API integration for content generation. |
| `app/api/photos/create-session/route.ts` | Creates a new Google Photos upload session. |
| `app/api/photos/get-token/route.ts` | Retrieves authentication token for Google Photos API. |
| `app/api/photos/list/route.ts` | Lists user's photos from Google Photos API. |
| `app/api/photos/list-selected/route.ts` | Lists specifically selected photos from user's collection. |
| `app/api/photos/poll-session/route.ts` | Polls upload session status for Google Photos. |
| `app/api/photos/proxy-image/route.ts` | Proxies image requests through the API. |
| `app/api/photos/vision/route.ts` | Handles Google Vision API integration for image analysis. |
| `app/api/transformations/[id]/route.ts` | Handles individual transformation operations by ID. |
| `app/api/transformations/list/route.ts` | Lists all available transformations for a user. |
| `app/api/transformations/save/route.ts` | Saves new transformation configurations. |
| `app/api/debug/network/route.ts` | Provides network debugging capabilities. |
| `app/components/AuthAwareEditor.tsx` | Editor component that is aware of the authenticated user; manages editing and previews. |
| `app/components/AuthAwareGallery.tsx` | Gallery component that shows only the photos of the authenticated user. |
| `app/components/AuthButton.tsx` | Button component that handles authentication state (login/logout). |
| `app/components/GooglePhotosPickerNew.tsx` | Updated version of Google Photos picker. |
| `app/components/ImageComp.tsx` | Displays individual images in gallery or editor. |
| `app/components/Navbar.tsx` | Navigation bar for the app. |
| `app/components/VisionResults.tsx` | Displays results from Google Vision API processing for user images. |
| `app/utils/download.ts` | Utility functions for downloading files. |
| `app/utils/geminiPrompt.ts` | Utility functions for generating prompts for Gemini API. |
| `app/utils/saveTransformation.ts` | Utility functions for saving transformation data. |
| `app/utils/visionValidation.ts` | Utility functions for validating Vision API results. |
| `app/editor/page.tsx` | Editor page component. |
| `app/gallery/page.tsx` | Gallery page component. |
| `app/try_it_now/page.tsx` | Try-it-now page component. |
| `app/styles/globals.css` | Global CSS styles for the application. |
| `app/layout.tsx` | Main layout component for the application. |
| `app/page.tsx` | Home page component. |
