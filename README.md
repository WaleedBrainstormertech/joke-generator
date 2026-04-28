# 😂 Random Joke Generator

A simple, interactive web application that fetches random jokes from an external API (JokeAPI) and displays them in a beautiful UI.

## Features

✅ **Random Jokes**: Fetches jokes from [JokeAPI](https://jokeapi.dev/)  
✅ **Multiple Joke Types**: Supports both single-line and two-part jokes  
✅ **Beautiful UI**: Modern gradient design with smooth animations  
✅ **Responsive Design**: Works perfectly on desktop, tablet, and mobile  
✅ **No Backend Required**: Runs entirely in the browser  
✅ **No Authentication**: Free API with no signup needed  
✅ **Error Handling**: Gracefully handles API failures

## How to Use

### Option 1: View Live (GitHub Pages)
Once GitHub Pages is enabled, visit:
```
https://WaleedBrainstormertech.github.io/joke-generator/
```

### Option 2: Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/WaleedBrainstormertech/joke-generator.git
   ```
2. Open `index.html` in your browser
3. Click "Get a Joke" to start!

## Enable GitHub Pages

1. Go to your repository settings: `Settings` → `Pages`
2. Under "Source", select `main` branch
3. Save and wait for deployment (usually takes 1-2 minutes)
4. Your site will be live at `https://WaleedBrainstormertech.github.io/joke-generator/`

## Technologies Used

- **HTML5**: Structure
- **CSS3**: Styling with gradients and animations
- **JavaScript (ES6+)**: Async/await for API calls
- **JokeAPI**: External API for random jokes

## API Details

**Endpoint**: `https://v2.jokeapi.dev/joke/Any?format=json`

**Response Types**:
- **Single**: One-liner jokes
- **Two-Part**: Setup + Punchline jokes

**Categories**: Programming, Knock-knock, General, Dad Jokes, and more!

## Customization

You can modify:
- **Colors**: Change the gradient in the CSS (`background: linear-gradient(135deg, #667eea 0%, #764ba2 100%)`)
- **Joke Categories**: Change `Any` to `Programming`, `Knock-knock`, or `General` in the API URL
- **Styling**: Adjust the CSS to match your preference

## Example

**API Response (Single-line)**:
```json
{
  "type": "single",
  "joke": "Why do programmers prefer dark mode? Because light attracts bugs!",
  "category": "Programming"
}
```

**API Response (Two-part)**:
```json
{
  "type": "twopart",
  "setup": "Why did the programmer quit his job?",
  "delivery": "Because he didn't get arrays.",
  "category": "Programming"
}
```

## License

This project is open source and available under the MIT License.

## Author

**WaleedBrainstormertech** - 2026

## Support

If you have questions or suggestions, feel free to open an issue on this repository!
