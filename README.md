# bringbackyellow

## Add pictures
Drop .jpg, .jpeg, .png, .webp or .gif files into `assets/images/<room>/`.
They appear in filename order. iPhone .heic files need converting to .jpg first.

## Change the rooms
Edit `_data/rooms.yml` and give each room a matching folder in `assets/images/`.
Rooms without pictures are hidden. Add a room to the menu in `_data/navigation.yml`.

## Look
The theme is Minimal Mistakes; colours are in `_sass/minimal-mistakes/skins/_yellow.scss`.

## Publish
1. Create a GitHub repository called `bringbackyellow`.
2. Push these files to the `main` branch.
3. In the repo: Settings > Pages > Deploy from a branch > `main` / `(root)`.

The site will be at https://<username>.github.io/bringbackyellow/

## Preview locally
    bundle install
    bundle exec jekyll serve
