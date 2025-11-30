# Research MCP Server

A powerful Model Context Protocol (MCP) server that provides AI-powered tools for researching, analyzing, and transforming academic papers.

## 🚀 Features

This MCP server offers four main tools for working with research papers:

### 1. **retrieve_related_papers**
Search for relevant research papers on any topic using Google Scholar (via SerpAPI).
- Returns top N papers with titles, authors, publication info, and summaries
- Includes citation counts for each paper
- Powered by SerpAPI's Google Scholar integration

### 2. **explain_paper**
Get an AI-powered explanation and summary of any research paper.
- Fetches paper content from URLs (arXiv, PDFs, etc.)
- Uses Google Gemini 3 Pro with URL context capabilities
- Provides structured summaries with:
  - Short abstract
  - Key findings in bullet points
  - Methods explained in simple language
  - Pros and cons analysis (when applicable)
  - Fundamental topics for deeper understanding
- Output optimized for 500-600 words

### 3. **paper_to_poster**
Transform research papers into professional visual posters.
- Downloads and analyzes the paper using Gemini 3 Pro
- Generates conference-ready scientific posters
- Includes structured sections: Title, Problem, Methods, Results, Insights, Limitations, Conclusions
- Returns a public URL to the generated poster image
- Images uploaded to ImgBB for easy sharing

### 4. **paper_to_podcast**
Convert research papers into engaging podcast audio.
- Creates a natural conversation between two hosts (Dr. Alex and Jordan)
- Generates an accessible 2-3 minute podcast script
- Converts script to multi-speaker audio using Gemini TTS
- Uploads audio to Bytescale for public access
- Makes complex research accessible to broader audiences

## 📋 Requirements

### API Keys
You'll need to obtain the following API keys:

1. **SERPAPI_API_KEY** - For paper search functionality
   - Get it from: [https://serper.dev](https://serper.dev)

2. **GEMINI_API_KEY** - For AI-powered explanations and content generation
   - Get it from: [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)

3. **IMGBB_API_KEY** - For poster image hosting
   - Get it from: [https://api.imgbb.com](https://api.imgbb.com)

4. **BYTESCALE_ACCOUNT_ID** and **BYTESCALE_API_KEY** - For podcast audio hosting
   - Get it from: [https://www.bytescale.com](https://www.bytescale.com)

### Python Dependencies
```
mcp
arxiv
google-genai
python-dotenv
serpapi
requests
httpx
```

## ⚙️ Installation

1. Clone this repository:
```bash
git clone <your-repo-url>
cd mcp-Research
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Create a `.env` file in the project root with your API keys:
```env
SERPAPI_API_KEY=your_serpapi_key_here
GEMINI_API_KEY=your_gemini_key_here
IMGBB_API_KEY=your_imgbb_key_here
BYTESCALE_ACCOUNT_ID=your_bytescale_account_id
BYTESCALE_API_KEY=your_bytescale_api_key
```

4. (Optional) Configure server host and port:
```env
BL_SERVER_HOST=0.0.0.0
BL_SERVER_PORT=80
```

## 🔧 Usage

### Running the Server

```bash
python src/server.py
```

The server will start on the configured host and port (default: `0.0.0.0:80`).

### Using with MCP Clients

This server implements the Model Context Protocol and can be used with any MCP-compatible client (like Claude Desktop, Cursor, or other AI assistants).

#### Example Tool Calls

**Search for papers:**
```
retrieve_related_papers("machine learning transformers", 5)
```

**Explain a paper:**
```
explain_paper("https://arxiv.org/pdf/1706.03762.pdf")
```

**Generate a poster:**
```
paper_to_poster("https://arxiv.org/pdf/1706.03762.pdf")
```

**Create a podcast:**
```
paper_to_podcast("https://arxiv.org/pdf/1706.03762.pdf")
```

## 🏗️ Architecture

- **Framework**: Built with FastMCP for streamable HTTP transport
- **Stateless Design**: Each request is independent (stateless_http=True)
- **AI Models**: 
  - Gemini 3 Pro Preview (text analysis)
  - Gemini 3 Pro Image Preview (poster generation)
  - Gemini 2.5 Flash TTS (podcast audio)
- **Search**: Google Scholar via SerpAPI
- **Hosting**: ImgBB (images), Bytescale (audio)

## 📝 Tool Parameters

### retrieve_related_papers
- `topic` (str): Research topic or keywords to search for
- `max_results` (int, default=3): Maximum number of papers to return

### explain_paper
- `paper_url` (str): URL to the research paper (arXiv, PDF, etc.)

### paper_to_poster
- `paper_url` (str): URL to the research paper PDF

### paper_to_podcast
- `paper_url` (str): URL to the research paper PDF

## 🎯 Use Cases

- **Literature Review**: Quickly find and summarize relevant papers
- **Research Communication**: Transform papers into accessible formats
- **Conference Preparation**: Generate professional posters automatically
- **Science Outreach**: Create podcast episodes explaining research
- **Education**: Help students understand complex papers
- **Academic Writing**: Get structured summaries of related work

## 🔒 Security Notes

- Store API keys securely in `.env` file (never commit to version control)
- The `.env` file is loaded with `override=True` to ensure fresh keys
- Server includes validation checks for missing API keys
- Add `.env` to your `.gitignore` file

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

[Add your license here]

## 🐛 Troubleshooting

**API Key Issues:**
- Ensure all required API keys are set in `.env`
- Check that `.env` file is in the project root
- Verify API keys are valid and have sufficient quota

**PDF Download Issues:**
- Some papers may require specific access permissions
- Ensure the URL points directly to a PDF file
- Try using the direct PDF link instead of abstract pages

**Audio/Image Upload Issues:**
- Check your Bytescale/ImgBB account quotas
- Verify API keys have upload permissions
- Large files may take longer to process

## 📧 Support

For issues and questions, please open an issue on GitHub.

---

Made with ❤️ using FastMCP and Google Gemini

