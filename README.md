# Cielo Barbería

A clean Spanish barbershop template in white and light blue, with services, COP prices, WhatsApp enquiries, a simple photo gallery, and an administrator photo manager.

This is the smaller companion to the original premium barbershop template. It has no testimonial section, loyalty program, payment simulation, chatbot, or complex appointment dashboard.

**The gallery backend is functional:** an authenticated administrator can upload photos and publish changes for all visitors. Public visitors with the page open receive gallery updates through a live connection. Real online use requires deploying the included Node.js server with persistent storage.

## Included features

- Spanish interface and prices in Colombian pesos.
- Responsive layouts, a mobile menu, keyboard controls, and larger-text preference.
- Three straightforward services and WhatsApp enquiry buttons.
- A simple gallery with captions, image enlargement, and a “Ver más fotos” button when needed.
- Short about section, sample hours, general Bogotá map, and configurable contact/social links.
- Password-protected photo administration with multiple-file selection and drag-and-drop.
- Image optimization before upload, titles, screen-reader descriptions, and thumbnail framing.
- Photo ordering, text edits, withdrawal, and restoration.
- Shared photo storage on the server, including persistence after restarts.

Branding, prices, hours, location, copy, and the initial stock photos are examples. Replace them with the real business details before a client launch.

## Run the website

Requires **Node.js 22 or newer**. No third-party packages or build step are needed.

1. Extract the ZIP and open the `cielo-barberia` folder in Visual Studio Code.
2. Copy `.env.example` to a file named `.env` in the same folder.
3. In `.env`, set `ADMIN_PASSWORD` to your own strong password of at least 12 characters. Do not share or commit this file.
4. Open a terminal in the project folder and run:

   ```sh
   npm start
   ```

5. Open [http://127.0.0.1:4175](http://127.0.0.1:4175).
6. Open [http://127.0.0.1:4175/admin.html](http://127.0.0.1:4175/admin.html) to manage photos.

Stop the server with `Ctrl+C`. If the password has not been configured, the public website still works and administrator login stays disabled.

You can open `public/index.html` directly for a visual preview of the template. Uploads and shared gallery updates require the server. Running `npm start` provides the complete experience.

## Upload and manage photos

1. Choose **Gestionar fotos** in the website footer and log in.
2. Select one or several JPG, PNG, or WebP files, or drag them into the upload area.
3. Add a short title and an accurate screen-reader description for every photo.
4. Select **Publicar fotos**. Published images appear in the shared gallery.
5. Use **Guardar cambios**, **Subir**, or **Bajar** to edit descriptions or reorder photos.
6. **Retirar** hides a photo. Restore it from **Fotos retiradas** when needed.

The starting gallery contains three illustrative stock images. You can withdraw them after adding the business’s own photos.

Descriptions should explain what appears in the image, for example: “Vista lateral de un degradado bajo con cabello corto y rizado en la parte superior.”

The manager accepts source images up to 10 MB, scales them to a maximum edge of 1600 pixels, and re-encodes them before upload. The server accepts up to 4 MB per optimized photo. This version allows 24 published photos and 100 total library records, including withdrawn photos. There is no permanent-delete button.

## Deploy for immediate online uploads

The website needs a **Node.js host with a persistent disk**. GitHub can store the source code, but GitHub Pages alone cannot execute this backend.

Configure the host as follows:

| Setting | Value |
| --- | --- |
| Runtime | Node.js 22 or newer |
| Start command | `npm start` |
| `ADMIN_PASSWORD` | Your private administrator password, at least 12 characters |
| `DATA_DIR` | Absolute path to a directory on the host’s persistent disk |
| `PUBLIC_ORIGIN` | Exact production origin, such as `https://your-domain.example` |
| `NODE_ENV` | `production` |
| `SECURE_COOKIES` | `true` |
| `PORT` | The port assigned by your hosting service |

Serve production traffic over HTTPS. Deploy this version at the domain root, and run one application instance sharing its own persistent disk. The server listens on all interfaces by default so a hosting proxy can reach it.

The live update endpoint is `/api/gallery/events`. If a proxy is used, allow streaming responses and avoid response buffering for that endpoint. New page loads always request the current gallery.

Administrator sessions expire after eight hours and are cleared when the server restarts. Gallery records and images remain on disk. Rotating the administrator password requires restarting the server, which also ends existing sessions.

**Persistent storage matters:** without an attached persistent disk, a hosting service may remove uploaded images and metadata during a restart or redeployment. Back up the complete `DATA_DIR` directory while the application is stopped to keep images and metadata consistent.

No GitHub upload or online deployment has been performed for this template.

## Customize the site

| File | What to change |
| --- | --- |
| `public/index.html` | Name, page title, descriptions, service prices, hours, about text, and map |
| `public/config.js` | City, address, business phone, email, WhatsApp, social links, and map link |
| `public/styles.css` | Colors, spacing, type, and responsive layouts |
| `public/assets/logo.svg` | Sample logo |
| `public/gallery-seed.js` | Initial sample gallery for a fresh installation |
| `public/admin.html` | Administrator interface |
| `public/GUIA.html` | Spanish quick guide for administrators |
| `server.mjs` | HTTP server, authentication, image storage, and gallery API |

For WhatsApp, enter the actual business number with country code and digits only. Social and map links should be full HTTPS URLs. Blank contact buttons show an explanatory message rather than sending visitors to a made-up business.

Change business branding in the HTML and logo as well as contact configuration. The `name` field in `config.js` is available for further customization; it does not replace all visible branding automatically.

CSS color variables:

| Variable | Default |
| --- | --- |
| `--blue` | `#1767c7` |
| `--sky` | `#edf7ff` |
| `--ink` | `#17354c` |
| `--white` | `#ffffff` |

The seed gallery is used only when the server first creates its gallery database. To change an existing shared gallery, use the photo manager. Opening the static HTML directly always uses the sample gallery.

## Storage and access

The server stores gallery metadata in `DATA_DIR/gallery.json` and uploaded files in `DATA_DIR/uploads/`. It does not write uploaded photos into the source folder or commit them to GitHub.

Administrator changes require authentication and a session validation token. Cookies use HttpOnly and SameSite protection; production cookies use Secure. Password attempts are rate limited. Uploaded file types and sizes are checked, and stale edits are rejected to avoid overwriting a newer gallery version.

Withdrawn images are hidden from the gallery and public media endpoint, but remain in the library for restoration. Administrators can access the withdrawn list. The password itself is not stored in gallery records.

Keep `.env` private. The supplied `.gitignore` excludes environment secrets, runtime photo data, logs, and `node_modules`. Use only public business information in `public/config.js`.

## Accessibility

The site includes semantic headings and landmarks, skip links, labeled controls, image descriptions, keyboard-operable dialogs, visible focus, announced status messages, reduced-motion styles, forced-color support, and larger-text controls. Administrators must add a description when uploading a photo.

Initial verification covers JavaScript syntax, HTML structure and label references, plus backend integration tests. Visual browser checks, mobile-device checks, and testing with NVDA, VoiceOver, or TalkBack remain necessary before a client launch. No WCAG certification is claimed. The external map has its own accessibility behavior.

## Testing

```sh
npm test
```

Tests verify authentication, protected files, request validation, upload rejection, shared image access, live update events, stale-edit handling, reordering, withdrawal/restoration, and persistence after a server restart. They use temporary storage and generated test credentials, leaving business data untouched.

## Assets and credits

The site uses system fonts and a local SVG logo. The three initial sample photographs and hero image load from Unsplash. New administrator uploads are served from your own server. External example photos and the Google Maps embed require an internet connection.

Use photos you own or have permission to publish. Replace the example privacy text with the business’s actual information and publishing practices before launch.

Created for Marcel Wilson with AI assistance. No reuse license has been selected; add a `LICENSE` file if you want to define reuse permissions for the project. Third-party assets keep their own applicable terms.
