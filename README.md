# 🎬 TMDB CLI Tool
***

A simple and powerful Command Line Interface (CLI) application built using Python that fetches movie data from The Movie Database (TMDB) API and displays it directly in your terminal.

This project helps you practice:
* API integration
* CLI development
* JSON handling
* Error handling
* Clean project structuring

## 🚀 Features
***

* Fetch Now Playing movies
* Fetch Popular movies
* Fetch Top Rated movies
* Fetch Upcoming movies
* Clean terminal output
* Graceful error handling

## 📂 Project Structure
***
```
tmdb-cli/
│
├── tmdb_app.py        # Main CLI application
├── api.py             # API handling logic
├── config.py          # API key and base configuration
├── requirements.txt   # Project dependencies
└── README.md          # Documentation
```

## 🧠 Prerequisites
***

* Python 3.8+
* TMDB API Key
* Basic terminal knowledge

## 🔑 Get TMDB API Key
***

1. Go to 👉 https://www.themoviedb.org/
2. Create an account
3. Navigate to Settings → API
4. Generate an API key

## 🔐 Set Environment Variable
***

### Linux / macOS
```bash
export TMDB_API_KEY="your_api_key_here"
```

### Windows (PowerShell)
```powershell
setx TMDB_API_KEY "your_api_key_here"
```

**Note:** Restart the terminal after setting it.

## 📦 Installation
***

Clone the repository:
```bash
git clone https://github.com/your-username/tmdb-cli.git
cd tmdb-cli
```

Install dependencies:
```bash
pip install -r requirements.txt
```

## ▶️ Usage
***

Run the CLI using:
```bash
python tmdb_app.py --type <movie_type>
```

### Available movie types:
* `playing` → Now Playing
* `popular` → Popular Movies
* `top` → Top Rated
* `upcoming` → Upcoming Movies

### Examples:
```bash
python tmdb_app.py --type popular
python tmdb_app.py --type top
python tmdb_app.py --type playing
python tmdb_app.py --type upcoming
```

## 📺 Sample Output
***
```
1. Oppenheimer (2023-07-19)
   Rating: 8.4
----------------------------------------
2. Barbie (2023-07-21)
   Rating: 7.3
----------------------------------------
```

## ⚠️ Error Handling
***

The application handles:
* Invalid movie type
* Missing API key
* Network/API failures

You'll receive meaningful error messages instead of crashes.

## 📚 Technologies Used
***

* Python
* Requests library
* TMDB API
* argparse

## 🧪 Future Improvements
***

* Search movies by name
* Pagination support
* Colored terminal output
* Export results to JSON
* Convert to installable CLI (`pip install`)
* Add unit tests

## 📸 Screenshots
<img width="1284" height="693" alt="image" src="https://github.com/user-attachments/assets/142e2f2d-4404-454d-8012-b1c27ac3012d" />
<img width="1575" height="693" alt="image" src="https://github.com/user-attachments/assets/e4445180-52e6-4cd2-97fd-3a1eaf7b9ad1" />
<img width="1600" height="677" alt="image" src="https://github.com/user-attachments/assets/3bf7da19-3e5a-4df3-a5c8-9254d43d3eca" />
<img width="1600" height="644" alt="image" src="https://github.com/user-attachments/assets/b149ce9f-e788-41f8-97ab-4c2570e68b89" />



## ⭐ Support
***
If you like this project, consider giving it a ⭐ on GitHub and sharing it with others!

Happy coding 🚀
