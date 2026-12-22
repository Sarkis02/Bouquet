# Bouquet

Pick flowers and a ribbon, add a note, and send someone a 3D bouquet as a link. When they open it, the buds bloom.

**Live site:** https://sarkis02.github.io/Bouquet/

## How it works

- **Flowers:** every petal is a small grid of points bent by math. There are no images or 3D models.
- **Text rendering:** each frame, the points are lit and dropped into a character grid, and brighter spots get denser characters. WebGL draws the letters and the glow.
- **Gift links:** the flowers, ribbon, names and message are packed into the part of the link after `#`. There is no database, and anyone who has the link can read the message.

Plain HTML, CSS and JavaScript in one file, with no build step. Open `index.html` in a browser to run it.
