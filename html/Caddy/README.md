# Caddy HTML Server for Student Projects

A simple and powerful web server setup using Caddy in Docker for serving HTML, CSS, and JavaScript projects. Perfect for students learning web development.

## 🚀 Quick Start

1. **Clone or download** this repository
2. **Start the server**:
   ```bash
   docker-compose up -d
   ```
3. **Open your browser** and visit: http://localhost:8080
4. **Add your HTML files** to the `html/` directory

## 📁 Project Structure

```
html-server/
├── docker-compose.yml     # Docker configuration
├── Caddyfile             # Caddy server settings
├── html/                 # 📂 Put your HTML files here
│   ├── index.html        # Main page (auto-served at /)
│   ├── sample.html       # Example page
│   ├── form-example.html # Form example
│   └── your-project/     # Organize in folders
│       ├── index.html    # Auto-served at /your-project/
│       ├── style.css
│       └── script.js
└── README.md            # This file
```

## 🎯 How to Use

### Adding Your HTML Files

1. **Single files**: Place directly in `html/` directory
    - `html/my-page.html` → Access at http://localhost:8080/my-page.html

2. **Project folders**: Create subdirectories for organized projects
   ```
   html/
   ├── portfolio/
   │   ├── index.html      # Accessed at /portfolio/
   │   ├── style.css
   │   └── about.html      # Accessed at /portfolio/about.html
   └── game/
       ├── index.html      # Accessed at /game/
       └── game.js
   ```

### Automatic Index Files

The server automatically serves `index.html` when you visit a directory:

- http://localhost:8080/ → Serves `html/index.html`
- http://localhost:8080/portfolio/ → Serves `html/portfolio/index.html`
- http://localhost:8080/project1/ → Serves `html/project1/index.html`

If no `index.html` exists, you'll see a directory listing of all files.

### Real-time Updates

- **No restart needed**: Save your HTML/CSS/JS files and refresh your browser
- **Instant changes**: The server serves files directly from your `html/` folder
- **No caching**: Changes appear immediately (perfect for development)

## 🛠️ Server Management

### Basic Commands

```bash
# Start the server (in background)
docker-compose up -d

# Stop the server
docker-compose down

# View server logs
docker-compose logs -f caddy

# Restart server
docker-compose restart

# Check if server is running
docker-compose ps
```

### Server Status

- ✅ **Running**: Green status in `docker-compose ps`
- 🔄 **Starting**: Wait a few seconds and check again
- ❌ **Stopped**: Use `docker-compose up -d` to start

## 🌐 Access URLs

| URL | Description |
|-----|-------------|
| http://localhost:8080 | Main server (serves index.html or file listing) |
| http://localhost:8080/filename.html | Direct file access |
| http://localhost:8080/folder/ | Folder access (serves folder/index.html) |
| http://localhost:8443 | HTTPS version (with self-signed certificate) |

## ✨ Features

### For Students
- **Easy setup**: One command to start serving files
- **No configuration**: Just add HTML files and they work
- **Folder organization**: Create projects in subdirectories
- **Live updates**: See changes instantly without restart
- **Directory browsing**: View all your files in the browser

### Technical Features
- **Automatic HTTPS**: Caddy provides HTTPS support automatically
- **Gzip compression**: Faster file loading
- **Request logging**: See what files are being accessed
- **No caching**: Development-friendly (changes appear immediately)
- **Cross-platform**: Works on Windows, Mac, and Linux

## 🎨 Example Projects

### Simple HTML Page
```html
<!-- html/hello.html -->
<!DOCTYPE html>
<html>
<head>
    <title>My First Page</title>
</head>
<body>
    <h1>Hello World!</h1>
    <p>This is my first web page.</p>
</body>
</html>
```
Access at: http://localhost:8080/hello.html

### Project with CSS
```
html/my-site/
├── index.html
├── styles.css
└── about.html
```
Access at: http://localhost:8080/my-site/

## 🔧 Troubleshooting

### Server Won't Start
```bash
# Check if port 8080 is already in use
docker-compose down
docker-compose up -d
```

### Can't Access Files
- Check that files are in the `html/` directory
- Ensure file names match exactly (case-sensitive)
- Try refreshing your browser

### Permission Issues
```bash
# Fix file permissions (Linux/Mac)
chmod -R 755 html/
```

### View Server Logs
```bash
# See what's happening
docker-compose logs caddy
```

## 📚 Learning Resources

### HTML/CSS/JavaScript Basics
- Create your files in the `html/` directory
- Use the browser's developer tools (F12) to debug
- Check the server logs if files aren't loading

### Best Practices for Student Projects
1. **Organize by project**: Create a folder for each assignment/project
2. **Use index.html**: Name your main file `index.html` for clean URLs
3. **Relative paths**: Use relative paths for CSS/JS files (`./style.css`)
4. **Test frequently**: Save and refresh browser often during development

### Sample Project Structure
```
html/
├── index.html              # Main portfolio/homepage
├── assignment1/
│   ├── index.html         # Assignment 1 main page
│   ├── style.css
│   └── images/
├── assignment2/
│   ├── index.html
│   ├── app.js
│   └── data.json
└── experiments/
    ├── canvas-demo.html
    ├── form-validation.html
    └── api-test.html
```

## 🤝 Support

If you encounter issues:
1. Check the troubleshooting section above
2. Look at the server logs: `docker-compose logs caddy`
3. Ensure Docker is running on your system
4. Try stopping and starting: `docker-compose down && docker-compose up -d`

## 📄 What's Included

- **Caddy Web Server**: Modern, automatic HTTPS-capable server
- **Docker Setup**: No need to install Caddy directly
- **Development Configuration**: Optimized for learning and development
- **Sample Files**: Example HTML pages to get started
- **Directory Browsing**: Easy file navigation

---

**Ready to start coding?** Add your HTML files to the `html/` directory and visit http://localhost:8080! 🎉