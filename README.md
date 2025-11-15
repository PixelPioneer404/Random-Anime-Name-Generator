# Random Anime Generator 🎲⚡

![Random Anime Generator](readme.png)

A visually stunning web application that generates random anime recommendations with beautiful backgrounds and animated transitions. Built with HTML, CSS (Tailwind), and vanilla JavaScript.

![Random Anime Generator](https://img.shields.io/badge/Status-Active-brightgreen)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwind-css&logoColor=white)

## ✨ Features

- **Random Anime Generation**: Click the generate button to discover random anime from a curated collection
- **Dynamic Backgrounds**: Each anime comes with its own beautiful background image
- **Animated Transitions**: Smooth hover effects and click animations for enhanced user experience
- **Glassmorphism Design**: Modern UI with frosted glass effects and backdrop blur
- **Responsive Layout**: Optimally designed for various screen sizes
- **Gradient Text Effects**: Each anime title features unique gradient styling
- **Rich Anime Database**: Includes popular titles with metadata (genre, year)

## 🎯 Anime Collection

The generator includes 8 popular anime titles:

| Anime | Genre | Year | Status |
|-------|--------|------|--------|
| **Demon Slayer** | Shonen | 2019 | ✅ |
| **My Hero Academia** | Shonen | 2016 | ✅ |
| **Jujutsu Kaisen** | Shonen | 2020 | ✅ |
| **Naruto** | Shonen | 2002 | ✅ |
| **Dragon Ball** | Shonen | 1986 | ✅ |
| **Chainsaw Man** | Shonen | 2022 | ✅ |
| **Kaiju No. 8** | Shonen | 2024 | ✅ |
| **One Piece** | Shonen | 1999 | ✅ |

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- No additional dependencies required!

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/PixelPioneer404/Random-Anime-Name-Generator.git
   ```

2. **Navigate to the project directory**
   ```bash
   cd Random-Anime-Name-Generator
   ```

3. **Open in your browser**
   ```bash
   # Option 1: Double-click index.html
   # Option 2: Use a local server
   python -m http.server 8080
   # Then visit http://localhost:8080
   ```

## 📁 Project Structure

```
Random-Anime-Generator/
├── index.html          # Main HTML file
├── script.js          # JavaScript functionality
├── output.css         # Compiled Tailwind CSS
├── README.md          # Project documentation
└── assets/
    ├── bg/            # Background images
    │   ├── CM.jpg     # Chainsaw Man
    │   ├── DB.jpg     # Dragon Ball
    │   ├── DS.jpg     # Demon Slayer
    │   ├── JJK.jpg    # Jujutsu Kaisen
    │   ├── KN8.jpg    # Kaiju No. 8
    │   ├── MHA.jpg    # My Hero Academia
    │   ├── Naruto.jpg # Naruto
    │   └── OP.jpeg    # One Piece
    ├── pfp/           # Profile/character images
    │   ├── CM.jpg     # Chainsaw Man character
    │   ├── DB.jpg     # Dragon Ball character
    │   ├── DS.jpg     # Demon Slayer character
    │   ├── JJK.jpg    # Jujutsu Kaisen character
    │   ├── KN8.jpg    # Kaiju No. 8 character
    │   ├── MHA.jpg    # My Hero Academia character
    │   ├── Naruto.jpg # Naruto character
    │   └── OP.jpg     # One Piece character
    └── multi.jpg      # Additional asset
```

## 🎨 Design Features

### Visual Elements
- **Glassmorphism UI**: Frosted glass effect with backdrop blur
- **Dynamic Gradients**: Unique color gradients for each anime title
- **Smooth Animations**: Hover and click transitions with scale effects
- **Typography**: Custom Google Fonts (Cinzel Decorative)
- **Responsive Design**: Optimized for desktop and mobile viewing

### Color Palette
- Background overlays with white transparency
- Gradient text effects using Tailwind's gradient utilities
- Consistent color scheme across all anime entries

## 🛠️ Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: Styling with Tailwind CSS framework
- **JavaScript (ES6+)**: DOM manipulation and event handling
- **Google Fonts**: Typography enhancement
- **Tailwind CSS**: Utility-first CSS framework

## 🔧 Customization

### Adding New Anime

To add a new anime to the collection, update the `animes` array in `script.js`:

```javascript
{
    "title": "Your Anime Title",
    "type": "Genre",
    "year": 2024,
    "backgroundImageURL": "./assets/bg/your-anime.jpg",
    "profileImageURL": "./assets/pfp/your-anime.jpg",
    "gradient": "bg-gradient-to-r from-color-500 via-color-400 to-color-400 font-bold text-4xl font-[Cinzel_Decorative] tracking-wide bg-clip-text text-transparent drop-shadow-[0_0_10px_rgba(0,0,0,0.3)]"
}
```

Don't forget to add the corresponding images to the `assets/bg/` and `assets/pfp/` directories!

### Styling Modifications

The project uses Tailwind CSS. You can modify styles by:
1. Editing classes in `index.html`
2. Updating the `output.css` file
3. Modifying gradient configurations in `script.js`

## 🌟 Future Enhancements

- [ ] Add more anime genres (Seinen, Shoujo, etc.)
- [ ] Implement anime details modal with synopsis
- [ ] Add favorites/bookmark functionality
- [ ] Include anime ratings and reviews
- [ ] Add search and filter capabilities
- [ ] Implement dark/light theme toggle
- [ ] Add anime trailer integration
- [ ] Include streaming platform links

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### How to Contribute

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**Rajbeer Saha**
- Designed & Developed with ❤️
- GitHub: [@PixelPioneer404](https://github.com/PixelPioneer404)

## 🙏 Acknowledgments

- Anime studios for creating amazing content
- Tailwind CSS team for the excellent framework
- Google Fonts for typography resources
- The anime community for inspiration

---

<div align="center">
  <p><strong>⭐ Star this repository if you found it helpful!</strong></p>
  <p>Made with ❤️ for anime lovers everywhere</p>
</div>