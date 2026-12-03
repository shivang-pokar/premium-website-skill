# Free photos and processing

## Finding photos

- Search Unsplash (web search with `site:unsplash.com/photos <subject>`, or the built-in browser) for photos that match the palette and the city. Prefer real local photos (landmarks, streets, the actual kind of food or service) over generic stock.
- Note each photo's page URL. Its ID is the last part of `unsplash.com/photos/<slug>-<ID>`.
- Download each photo into its own fresh folder for raw files:
  ```bash
  mkdir -p assets/raw && curl -sL "https://unsplash.com/photos/<ID>/download?force=true&w=2400" -o assets/raw/<name>.jpg
  file assets/raw/<name>.jpg   # must say JPEG image data, not HTML
  ```
- **Look at every photo yourself** (Read the image) before using it. Reject it for the wrong subject, visible logos or brand names, watermarks, people's faces that are the main focus (for an invented brand), or colours that fight the palette. A photo that "probably" shows the right thing is not checked.
- Record every photo in `assets/img/credits.txt` (file name, then page URL) and credit them in the footer with links. The Unsplash License doesn't require credit, but it is good practice and it looks honest.
- The user's own photos and logo always win over stock. Put them in as they are, untouched.

## Processing (ffmpeg)

Web size, about 1600px on the long side:
```bash
ffmpeg -y -i assets/raw/<name>.jpg -vf "scale='min(1600,iw)':-2" -q:v 4 assets/img/<name>.jpg
```

Round cut-out (plates, products, faces in circles) as a transparent PNG. Set the crop to centre the subject (find it by looking at the image), then:
```bash
ffmpeg -y -i assets/raw/<name>.jpg -vf "crop=<w>:<w>:<x>:<y>,scale=560:560,format=rgba,geq=r='r(X,Y)':g='g(X,Y)':b='b(X,Y)':a='255*clip((278-hypot(X-280,Y-280))/2,0,1)'" assets/img/<name>.png
```
WebP output may not be available (`Unknown encoder 'libwebp'`). Use PNG for cut-outs and JPEG for photos.

Check every processed file by looking at it again: is the subject centred, and are the edges clean?

## Keep the deploy folder clean

`assets/raw/` and any review screenshots never go online. Mention this in `README.md`.
