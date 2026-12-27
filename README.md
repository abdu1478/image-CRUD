# Image Upload App

Upload images to MongoDB and fetch them back by ID or name. Built with **React, Tailwind CSS, Axios, Node.js, Express, Multer and MongoDB**.

## What it does

- Upload a JPEG, PNG or GIF up to 5 MB, stored in MongoDB
- Refuses a second image with the same file name
- Fetch and show an image by ID or by name
- Delete all images at once, after a confirmation

It does not update or delete single images.

## Project structure

```
dataFetcher/            React app for uploading
dataFetcher/Back-End/   Express API
displayData/            React app for fetching and deleting
```

## Getting started

You need Node.js and MongoDB running locally. The API connects to `mongodb://127.0.0.1:27017/mern_images` and listens on port 5000.

```bash
git clone https://github.com/abdu1478/image-CRUD.git
cd image-CRUD/dataFetcher/Back-End
npm install
npm start
```

Then start each React app in its own terminal, from the project root:

```bash
cd dataFetcher && npm install && npm run dev
cd displayData && npm install && npm run dev
```

## API

| Method | Route               | Description                        |
|--------|---------------------|------------------------------------|
| POST   | `/upload`           | Upload an image (form field `image`) |
| GET    | `/image/:id`        | Fetch an image by ID               |
| GET    | `/image/name/:name` | Fetch an image by name             |
| DELETE | `/uploads`          | Delete all images                  |

The API has no authentication, so run it locally only.

## License

MIT

## Author

**Abdurahman Seid**: [@abdu1478](https://github.com/abdu1478)
