# Apache HTML Server for Student Projects

A professional web server setup using Apache HTTP Server in Docker for serving HTML, CSS, and JavaScript projects. Perfect for students learning web development with industry-standard technology.

## 🚀 Quick Start

1. **Download the files** and create this structure:
   ```
   apache-server/
   ├── docker-compose.yml
   ├── httpd.conf
   └── html/
   ```

2. **Start the server**:
   ```bash
   docker-compose up -d
   ```

3. **Open your browser** and visit: http://localhost:8080

4. **Add your HTML files** to the `html/` directory

## 📁 Project Structure

```
html/Apache/
├── docker-compose.yml     # Docker configuration
├── httpd.conf            # Apache server configuration
├── html/                 # 📂 Put your HTML files here
│   ├── index.html        # Main page (auto-served at /)
│   └── your-projects/    # Your own work
│       ├── assignment1/
│       │   ├── index.html
│       │   └── style.css
│       └── portfolio/
│           ├── index.html
│           ├── about.html
│           └── contact.html
└── README.md            # This file
```

## 🎯 How to Use

### Adding Your HTML Files

1. **Single files**: Place directly in `html/` directory
    - `html/my-page.html` → Access at http://localhost:8080/my-page.