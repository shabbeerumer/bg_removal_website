# Background Remover Pro

A modern, professional web application that removes backgrounds from images using AI technology. Built with HTML, CSS, and JavaScript, featuring a clean and intuitive user interface.

![Background Remover Pro](https://github.com/user-attachments/assets/bb144a9f-818d-4236-9da2-1326d7e80f62)
 <!-- You can add a screenshot of your application here -->

## Features

- 🎯 One-click background removal
- 🖼️ Support for JPG and PNG images
- 📱 Fully responsive design
- ⚡ Real-time preview
- 💾 Easy download of processed images
- 🎨 Modern UI with smooth animations
- 📤 Drag and drop file upload
- 🔄 Loading states and error handling

## Technologies Used

- HTML5 & Canvas API
- CSS3 (CSS Variables, Flexbox, Grid)
- JavaScript (ES6+ Modules)
- Bootstrap 5.3.3
- [`@huggingface/transformers`](https://huggingface.co/docs/transformers.js) + `briaai/RMBG-1.4` (100% Free Client-Side AI)
- Google Fonts (Inter)

## Getting Started

### Prerequisites

- A modern web browser
- A local or static web server (e.g., VS Code Live Server, `npx serve`, or Python `http.server`) — required for ES modules

### Installation

1. Clone or download the repository.
2. Serve the folder with any static server and open `index.html` in your browser. No API key is required!

## Usage

1. Click the upload area or drag and drop an image file
2. Click the "Remove Background" button
3. Wait for the processing to complete
4. View the before/after comparison
5. Click "Download Result" to save your processed image

## Project Structure

```
background-remover-pro/
├── index.html        # Main HTML file & client logic
├── styles.css        # Styles and animations
└── README.md         # Documentation
```

## Features in Detail

### Modern UI Components

- Gradient hero section
- Drag and drop upload zone
- Interactive buttons with hover states
- Side-by-side image comparison
- Loading indicators
- Responsive design for all screen sizes

### Error Handling

- File type validation
- Size limit checks
- API error handling
- User feedback for all actions

### Animations

- Smooth hover effects
- Loading spinners
- Fade-in animations for results
- Interactive state changes

## AI Processing

This project runs **100% client-side AI** in the user's browser using `@huggingface/transformers` (`briaai/RMBG-1.4`), meaning:

- **Zero API costs** and **unlimited usage**
- **Privacy-friendly**: images never leave the user's device
- Supports **Transparent**, **Studio White**, **Passport Blue**, **Soft Gray**, and **Custom** backgrounds
- Includes **E-Commerce (1000×1000)** and **Passport (35×45mm)** output presets

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- [Remove.bg](https://www.remove.bg) for the background removal API
- [Bootstrap](https://getbootstrap.com) for the CSS framework
- [Google Fonts](https://fonts.google.com) for the Inter font family
