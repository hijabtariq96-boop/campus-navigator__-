# Smart Campus Navigator — Emerson University Multan

Complete project bundle for **Emerson University Multan**, structured so all frontend files, data records, C++ server code, and all 19 `images/*.jpg` files are included cleanly.

## Folder & File Structure

- `index.html` — Main page layout, navigation, route & Google Maps view, searchable/filterable location directory, facilities section, and About section.
- `style.css` — Responsive styles for desktop, tablet, and mobile screens.
- `script.js` — Interactive route selection, search, category filtering, and fallback campus data so everything works reliably on GitHub Pages.
- `campus_data.json` — Structured data for 19 campus locations and 8 student/academic facilities.
- `images/` — All 19 required `.jpg` campus image files (`entrance.jpg`, `main-building.jpg`, `al-ghazali-hall.jpg`, `computer-science.jpg`, `emerging-computing.jpg`, `business-administration.jpg`, `mathematics-statistics.jpg`, `english-department.jpg`, `media-creative-arts.jpg`, `cafeteria.jpg`, `bank.jpg`, `dispensary.jpg`, `print-shop.jpg`, `sports-ground.jpg`, `girls-ground.jpg`, `library.jpg`, `computer-lab.jpg`, `chemistry-lab.jpg`, `classroom.jpg`).
- `backend/navigator.cpp` — Simple C++ HTTP server (`httplib.h`) on port `8080` serving `/` and `/api/locations`.

## GitHub & GitHub Pages Setup

1. Extract the ZIP archive completely.
2. Upload `index.html`, `style.css`, `script.js`, `campus_data.json`, `README.md`, the `backend/` folder, and the `images/` folder (with all 19 `.jpg` files inside `images/`) to the root of your repository.
3. In **Settings -> Pages**, confirm the source branch is `main` and folder is `/ (root)`.
