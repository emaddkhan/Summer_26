# Summer 26 — Backend Learning Journey

Backend projects built by [Emad Khan](https://github.com/emaddkhan) during a summer of learning Node.js, Express and MongoDB (2026). Each folder under `backened/` is a step: from first Node scripts to complete apps with authentication, file uploads and role-based dashboards.

> **Standalone project that grew out of this repo:** [HRMS](https://github.com/emaddkhan/hrms) (from `backened/HRMS/`) — a role-based human resource management system.

## Backend projects (`backened/`)
| Folder | What it covers |
|---|---|
| `node js` | Node.js fundamentals and first server scripts |
| `form handling` | Handling and validating HTML forms in Express |
| `rest api` | Building REST APIs with Express |
| `Mongodb` | MongoDB basics and Mongoose models |
| `DATA ASSOCIATION mongoDB`, `data asscociation mini project` | Referencing/associating documents between collections |
| `authentication`, `authenticattion part 2` | Register/login, bcrypt hashing, JWT cookies |
| `multer` | File/image uploads with Multer |
| `mini project` | Small combined backend exercise |
| `project` | Practice project combining the above |
| `short-url` | URL shortener (Express + MongoDB + nanoid) |
| `social media data asscociation` | Mini social media app: auth, posts, likes, edit, followers/following, profiles (EJS + MongoDB) |
| `chat app` | Quick chat app — React/Tailwind client with login page (in progress) |
| `HRMS` | Human resource management system — now its own repo: [hrms](https://github.com/emaddkhan/hrms) |

## Portfolio experiments (`portfolio/`)
HTML/CSS portfolio section experiments (about, contact, experience, stack, work) and design explorations.

## Running a project
```bash
cd "backened/<folder>"
npm install
node app.js   # or the entry file named in that folder's package.json
```
Projects that use environment variables expect a local `.env` file (never committed). MongoDB projects expect a local MongoDB instance unless configured otherwise.

## Author
**Emad Khan** — [GitHub](https://github.com/emaddkhan) · [LinkedIn](https://www.linkedin.com/in/emad-khan-38046329b/)
