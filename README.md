# 💬 Chat Analyser AI

![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-API-000000?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-Visualization-FF6384?logo=chartdotjs&logoColor=white)

**Transform everyday conversations into meaningful insights.**

[Live demo](https://chat-analyser-ai.vercel.app/) · [Report an issue](https://github.com/miraikairos/chat-analyser-ai/issues) · [License (ISC)](LICENSE)

Chat Analyser AI is a multi-platform conversation analytics application that transforms exported chat histories into interactive visualizations, communication statistics and behavioral insights.

It helps users explore communication patterns, engagement trends and conversation dynamics across WhatsApp, Instagram and Telegram.

---

## 🚀 Features

### 📊 Conversation Analytics

- Total message count and participant statistics
- Individual message contributions
- Most active participants
- Daily and monthly activity analysis
- Conversation activity over time
- Emoji usage analysis
- Communication frequency patterns

### 🧠 Behavioral Insights

- Who Cares More
- Flirting Meter
- Attachment Style Analysis
- Interest Over Time
- Conversation Phase Detection
- Engagement and interaction patterns

Behavioral insights are heuristic estimates based on messaging patterns and should not be interpreted as psychological assessments or definitive conclusions about relationships.

### 📈 Interactive Visualizations

- Message distribution charts
- Activity heatmaps
- Monthly conversation trends
- Time-of-day activity analysis
- Participant comparison charts
- Interactive statistical dashboards

### 🔗 Shareable Reports

- Generate conversation analysis reports
- Create unique report links
- Retrieve previously generated reports
- Share insights through accessible URLs

---

## 📱 Supported Platforms

| Platform | File Format | Support |
|----------|-------------|---------|
| WhatsApp Android | .txt | ✅ |
| WhatsApp iOS | .txt | ✅ |
| Telegram | .html, .json | ✅ |
| Instagram | .json | ✅ |

---

<details>
<summary>View the in-app chat import guide</summary>

![Chat import guide](import-guide.png)

![Additional chat import instructions](import2.png)

</details>

> Export formats vary by device and locale. The parser currently expects supported date and message formats; some exports may need additional parsing support.

## ⚙️ How It Works

1. Export your conversation from a supported messaging platform.
2. Upload the exported chat file.
3. The backend parses and normalizes the conversation data.
4. Analytical algorithms calculate communication statistics and behavioral indicators.
5. The frontend generates interactive charts and insights.
6. Optionally, generate a shareable report.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Chat Export] --> B[File Upload]
    B --> C[Express.js Backend]
    C --> D[Chat Parser]
    D --> E[Data Normalization]
    E --> F[Analytics Engine]
    F --> G[Statistical Insights]
    F --> H[Behavioral Insights]
    G --> I[Interactive Dashboard]
    H --> I
    I --> J[Generate Report]
    J --> K[(MongoDB)]
    K --> L[Shareable Report URL]
```

---

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Application structure |
| CSS3 | Styling and responsive design |
| JavaScript | Application logic |
| Chart.js | Interactive data visualization |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Report storage |
| Mongoose | Database modeling |
| Multer | File upload handling |
| Cheerio | HTML chat parsing |
| dotenv | Environment configuration |
| CORS | Cross-origin communication |

---

## 🖥️ Getting Started

### Prerequisites

- Node.js (v22.12 or newer recommended)
- npm
- MongoDB Atlas or a local MongoDB instance
- Git

### 1. Clone the repository

```bash
git clone https://github.com/miraikairos/chat-analyser-ai.git
```

### 2. Navigate to the project directory

```bash
cd chat-analyser-ai
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Copy `.env.example` to `.env` in the project root and update the values if needed.

```env
MONGO_URI=mongodb://127.0.0.1:27017/chat_analyser
PORT=5000
```

Alternatively, provide your MongoDB Atlas connection string.

Never commit your `.env` file or database credentials.

### 5. Start the backend server

```bash
npm start
```

The backend will run at:

```text
http://localhost:5000
```

### 6. Run the frontend

Open `index.html` using a static server such as VS Code Live Server. To use the local backend, replace the hosted API base `https://chat-analyser-ai-1.onrender.com` in `index.html` with `http://localhost:5000`. The backend currently generates report links using the hosted Vercel URL; adjust that URL in `server.js` when testing locally.

---

## 📡 API Documentation

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Check server availability |
| POST | `/analyse` | Upload and analyze a chat file |
| GET | `/stats` | Retrieve application statistics |
| POST | `/share-report` | Generate a shareable report |
| GET | `/report/:id` | Retrieve a stored report |

### Example API Request

```bash
curl -X POST http://localhost:5000/analyse \
  -F "file=@chat.txt"
```

---

## 🔐 Privacy and Security

Chat histories may contain sensitive personal information.

- Only upload conversations you have permission to process.
- Avoid uploading confidential or sensitive information.
- Shared reports may contain conversation data stored in MongoDB.
- Treat generated report links as sensitive. Report retrieval currently uses the report ID without authentication.
- The current `/stats` endpoint uses the most recently analyzed chat in server memory. Avoid deploying it publicly with confidential data until request isolation and access controls are implemented.
- Use anonymized or synthetic chat data during development.

---

## 🎯 Project Objectives

- Make conversation analytics accessible to non-technical users.
- Support multiple messaging platforms through a unified interface.
- Transform unstructured conversation data into understandable insights.
- Provide reusable chat parsing and analytics functionality.
- Encourage community-driven improvements to conversation analytics.

---

## 🗺️ Roadmap

- [ ] Advanced NLP-based sentiment analysis
- [ ] Multilingual conversation analysis
- [ ] Additional messaging platform support
- [ ] PDF report export
- [ ] Local-only privacy mode
- [ ] Improved large-file processing
- [ ] Automated parser testing
- [ ] Advanced conversation comparison
- [ ] Automatic report expiration and authenticated report access
- [ ] Isolate analysis data between users
- [ ] Improved accessibility

---

## 🤝 Contributing

Contributions are welcome!

Whether you are fixing bugs, improving documentation, adding new chat parsers or developing analytical features, your contributions can help improve the project.

### Contribution Guidelines

1. Fork the repository.
2. Create a new feature branch.

```bash
git checkout -b feature/new-feature
```

3. Make and test your changes.
4. Commit your changes.

```bash
git commit -m "Add new feature"
```

5. Push your branch.

```bash
git push origin feature/new-feature
```

6. Open a Pull Request.

### Areas Where You Can Contribute

- Chat parsing algorithms
- Data visualization
- Natural language processing
- Performance optimization
- Privacy and security
- UI/UX improvements
- Documentation and testing

Please use synthetic conversation data when submitting examples or test cases.

---

## 🐛 Reporting Issues

Found a bug or have a feature suggestion?

Open an issue on the GitHub repository:

[Report an Issue](https://github.com/miraikairos/chat-analyser-ai/issues)

Please include steps to reproduce the issue, expected behavior and relevant technical details without exposing private conversations.

---

## 👨‍💻 Author & Maintainer

**Hritik Kumar Prajapati**

- GitHub: [@miraikairos](https://github.com/miraikairos)
- Role: Creator and Primary Maintainer

---

## 📄 License

This project is released under the [ISC License](LICENSE).

## ⭐ Support the Project

If you find Chat Analyser AI useful, consider starring the repository, sharing it with other developers or contributing to its development.

Every contribution helps improve the project.
