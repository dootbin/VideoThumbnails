# VideoThumbnails

A custom HTML5 video player with thumbnail preview on hover functionality. When users hover over the progress bar, video thumbnails are displayed corresponding to that position in the video, similar to YouTube's preview feature.

## Features

- **Thumbnail Preview on Hover**: Displays video thumbnails when hovering over the progress bar
- **Custom Video Controls**: Fully customized playback controls replacing native browser controls
- **Play/Pause Toggle**: Single button with icon state changes
- **Stop Button**: Reset video to beginning
- **Progress Bar**: Visual playback progress with click-to-seek functionality
- **Volume Control**: Slider-based volume adjustment
- **Mute Toggle**: Quick mute/unmute with icon feedback
- **Fullscreen Mode**: Expand video to fullscreen (cross-browser support)
- **Time Display**: Current time and duration display
- **Cover Image**: Decorative cover image that fades out on play
- **CSS Shadow Effects**: Stylish drop shadow effect on video container
- **Smoke Animation**: CSS keyframe animation on title text

## Tech Stack

- **HTML5** - Video element with custom controls
- **CSS3** - Custom styling, animations, and Font Awesome icons
- **JavaScript/jQuery** - Player logic and interactivity
- **WebVTT** - Video Text Tracks for thumbnail timing metadata
- **Modernizr** - Feature detection for browser compatibility

## Requirements

- Modern web browser with HTML5 video support
- Video files in WebM and/or MP4 format
- Thumbnail images for preview functionality

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/dootbin/VideoThumbnails.git
   cd VideoThumbnails
   ```

2. Serve with a local development server:
   ```bash
   # Using Python
   python -m http.server 8000

   # Using Node.js
   npx serve
   ```

3. Navigate to `http://localhost:8000/videoCustomControls.html`

## Usage

### Basic Playback
- Click the **Play** button or anywhere on the progress bar to start playback
- The cover image fades out automatically when video starts
- Click **Pause** to pause, **Stop** to reset to beginning

### Thumbnail Preview
- Hover over the progress bar to see thumbnail previews
- Thumbnails update based on cursor position
- Move cursor along the bar to preview different parts of the video

### Volume Control
- Use the volume slider to adjust volume
- Click the speaker icon to mute/unmute
- Last volume setting is remembered when unmuting

### Seeking
- Click anywhere on the progress bar to jump to that position
- Progress bar fills to show current playback position

## Project Structure

```
VideoThumbnails/
├── videoCustomControls.html    # Main HTML page with video player
├── thumbs.vtt                  # WebVTT file mapping timestamps to thumbnails
├── README.md                   # Project documentation
├── .gitignore                  # Git ignore rules
├── css/
│   └── controls.css            # Player styling and animations
├── js/
│   ├── controls.js             # Video player logic and event handlers
│   └── modernizr.custom.js     # Browser feature detection
├── fonts/
│   └── fontawesome.*           # Icon font files (eot, svg, woff, ttf)
├── images/
│   ├── videoCover02.jpg        # Video cover image
│   └── thumbs/                 # Thumbnail images (thumb1.png - thumb91.png)
└── media/
    ├── Needlegun.mp4           # Video file (MP4 format)
    └── Needlegun.webm          # Video file (WebM format)
```

## How Thumbnail Preview Works

1. **WebVTT Track**: The `thumbs.vtt` file maps time ranges to thumbnail image URLs
2. **Mouse Position**: On hover, mouse position is converted to video time
3. **Cue Matching**: The corresponding VTT cue is found for that timestamp
4. **Thumbnail Display**: The thumbnail image is loaded as a CSS background
5. **Position Update**: Thumbnail follows cursor along the progress bar

### VTT Format Example
```
WEBVTT

00:00.000 --> 00:01.100
images/thumbs/thumb1.png

00:01.100 --> 00:02.100
images/thumbs/thumb2.png
```

## Customization

### Adding Your Own Video

1. Place video files in the `media/` folder
2. Update the `<source>` elements in the HTML
3. Generate thumbnails for your video (1 per second recommended)
4. Update `thumbs.vtt` with timestamp-to-thumbnail mappings

### Generating Thumbnails

Use FFmpeg to extract thumbnails:
```bash
ffmpeg -i video.mp4 -vf "fps=1" images/thumbs/thumb%d.png
```

### Styling

Customize the player appearance in `css/controls.css`:
- Change the accent color (default: `#47a3da`)
- Modify button sizes and spacing
- Adjust progress bar height and styling

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Internet Explorer 9+ (with fallbacks)

## License

MIT License
