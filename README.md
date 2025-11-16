# 🚇 BVG Departures Board

A real-time departure board for Berlin's public transportation system (BVG), designed to look like the LED displays you see at metro stations.

## Features

### 📋 Setup Page
- **Station Search**: Quickly find any BVG station with autocomplete
- **Platform Selection**: Choose specific platform and direction
- **Saved Configurations**: Save up to 10 favorite station/platform combinations in browser storage
- **Quick Access**: One-click loading of saved configurations

### 📺 LED Display Page
- **Authentic LED Style**: Orange text on black background mimicking real metro displays
- **Real-time Updates**: Automatically refreshes every 15 seconds
- **Three Departures**: Shows the next 3 upcoming trains
- **Time Countdown**: Displays minutes until arrival
- **Blinking Alert**: Times blink when train is arriving NOW or in 1 minute
- **Clean Table Layout**: Unified display without individual borders

## Demo

### Setup Page
Configure your station and platform:

![Setup Page](screenshots/setup-page.png)

### LED Display
Real-time departures in LED style:

![LED Display](screenshots/led-display.png)

## Usage

### First Time Setup
1. Open `bvg-departures.html` in your browser
2. Search for your station (e.g., "Alexanderplatz")
3. Select your desired platform and direction
4. Click "Start Display"

### Using Saved Configurations
1. Click any saved configuration from the "Saved Configurations" section
2. Instantly jump to the LED display for that platform

### Returning to Setup
- Click the "⚙️ Settings" button in the display header to return to setup page

## Technical Details

### Built With
- Pure HTML, CSS, and JavaScript (no dependencies)
- BVG Transport REST API: https://v6.bvg.transport.rest
- LocalStorage for saving configurations

### Browser Compatibility
- Works in all modern browsers (Chrome, Firefox, Safari, Edge)
- Requires JavaScript enabled
- Requires internet connection for API access

### Data Updates
- Display refreshes every 15 seconds
- Shows departures for the next 60 minutes
- Filters by selected platform and direction

## Installation

### Option 1: Download and Open
1. Download `bvg-departures.html`
2. Open it in any web browser
3. No installation or build process required!

### Option 2: GitHub Pages
1. Fork this repository
2. Go to Settings → Pages
3. Set source to main branch
4. Your app will be available at `https://[username].github.io/BVG-Table/`

## Local Storage

Your saved configurations are stored locally in your browser using `localStorage`. This means:
- ✅ No data is sent to any server
- ✅ Your preferences persist between sessions
- ✅ Works offline after first load (though departures won't update)
- ⚠️ Clearing browser data will remove saved configurations

## API

This project uses the public BVG Transport REST API:
- Documentation: https://v6.bvg.transport.rest/api.html
- Endpoint: `https://v6.bvg.transport.rest`
- No API key required

## Features in Detail

### LED Display Styling
- **Monospace Font**: Courier New for authentic LED look
- **Orange Glow**: Text shadow for LED glow effect
- **Dark Background**: Pure black (#000) background
- **Subtle Separators**: Minimal lines between rows
- **Responsive**: Adapts to different screen sizes

### Time Display Logic
- **"NOW"**: Trains departing in 0 minutes or already departed
- **"1 min"**: Trains departing in 1 minute (blinks)
- **"X min"**: Normal countdown for other trains
- **Blinking**: Applied to imminent departures (NOW and 1 min)

## Contributing

Feel free to:
- Report bugs via GitHub Issues
- Suggest features
- Submit pull requests

## License

MIT License - Feel free to use and modify as needed.

## Acknowledgments

- BVG Transport REST API by [derhuerst](https://github.com/derhuerst)
- Inspired by real BVG LED departure boards in Berlin metro stations

## Screenshots

### Mobile View
The app is fully responsive and works great on mobile devices.

### Saved Configurations
Quickly access your most-used platforms:
- Home to Work commute
- Work to Home commute
- Weekend destinations

---

**Made with ❤️ for Berlin commuters**
