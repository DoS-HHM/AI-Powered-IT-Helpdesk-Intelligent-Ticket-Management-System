# AI-Assisted IT Ticket Management System

A full-stack helpdesk application for creating, tracking, and resolving IT support tickets. It uses AI-assisted ticket categorisation and semantic similarity search to help identify relevant engineers and related tickets.

## Features

- **Ticket management:** Users can submit tickets and view their own requests.
- **AI-assisted classification:** Ticket descriptions are analysed to suggest a department and priority.
- **Engineer matching:** Semantic similarity search compares ticket descriptions with engineer expertise.
- **Similar ticket lookup:** Retrieves related tickets to provide additional context.
- **Role-based workflows:** Separate user, admin, and engineer access for common ticket-management tasks.
- **Ticket resolution:** Engineers can add resolutions, while admins can assign and close tickets.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React, Vite, Tailwind CSS, Axios, React Router |
| Backend | Node.js, Express.js |
| Database | MongoDB with Mongoose |
| AI and embeddings | Google Gemini 2.5 Flash, Google Generative AI Embeddings |
| Semantic search | LangChain, Pinecone |
| Authentication | JWT, bcrypt |

## Application Flow

1. A user submits an IT support ticket.
2. The backend sends the ticket description to the AI service for a suggested category, priority, and summary.
3. The ticket is stored in MongoDB and its text is added to the ticket vector index.
4. The system searches the engineer index for profiles with relevant expertise and retrieves similar tickets.
5. The ticket can then be reviewed, assigned, resolved, and closed through the relevant role-based workflow.

AI classifications and similarity results are suggestions generated from the configured services; they should not be treated as guaranteed decisions.

## Project Structure

```text
project-root/
├── backend/      # Express API, database models, AI and vector-search services
├── frontend/     # React application
└── README.md
```

## Local Setup

### Prerequisites

- Node.js and npm
- MongoDB (local instance or a hosted connection)
- Google Generative AI API key
- Pinecone account and API key

### 1. Configure the backend

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/` and provide the required values:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GOOGLE_GENAI_API_KEY=your_google_genai_api_key
PINECONE_API_KEY=your_pinecone_api_key
MAIL_USER=your_mailbox_address
MAIL_PASS=your_mailbox_password_or_app_password
```

The backend code expects two Pinecone indexes named `ticket-match` and `engineer-match`. Configure them for the embedding model used by the project.

Start the backend:

```bash
npm run dev
```

### 2. Configure the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite. Make sure the frontend's API configuration points to the backend address and port you are using.

## Notes

- Keep API keys, database credentials, and mailbox credentials out of source control. Do not commit your `.env` file.
- The backend includes an IMAP listener that checks and parses unread mailbox messages. In the current implementation, it logs the message content; it does **not** automatically create support tickets from emails.
- External services such as Gemini and Pinecone must be configured for the AI and semantic-search features to work.

## Acknowledgement

This project is based on the implementation in the [original AI-Based Centralized IT Ticketing System repository](https://github.com/adityasingh9170843/AI-Based-Centralized-IT-Ticketing-System). Please retain appropriate attribution and verify the original project's usage terms before redistributing or publishing a copy.
