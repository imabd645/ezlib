# image

Pure-EZ image decoding and Y4M frame generation using Windows GDI+ FFI.

```ez
use "image"
```

**Version:** 0.1.0

## Quick Start

```ez
use "image"

info = await Image.info("media/photo.jpg")
out str(info["width"]) + "x" + str(info["height"])

await Image.toY4M("media/photo.jpg", "logs/camera_frame.y4m", 406, 720, 30)
```

## API

### `Image.available()` → `bool`
Returns `true` when GDI+ is available.

### `Image.info(path)` → `dict`
Returns `{"width": int, "height": int}` for an image (PNG, JPEG, GIF, BMP, TIFF).

```ez
info = await Image.info("photo.png")
out info["width"]
out info["height"]
```

### `Image.width(path)` → `int`
Image width.

### `Image.height(path)` → `int`
Image height.

### `Image.toY4M(sourcePath, outPath, width = 406, height = 720, fps = 30)` → `string`
Decodes the image, cover-crops/resizes to `width`×`height`, flattens transparency onto white, converts RGB to YCbCr 4:2:0, and writes a one-frame Y4M file. Returns `outPath`.

```ez
await Image.toY4M("photo.png", "frame.y4m")
await Image.toY4M("photo.png", "frame.y4m", 640, 480, 30)
```

### `ImageError`
Raised when an image cannot be read, written, or converted.

```ez
try {
    await Image.toY4M("missing.png", "frame.y4m")
} catch (ImageError e) {
    out "Image error: " + str(e)
}
```
