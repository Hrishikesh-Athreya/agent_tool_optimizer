# my-locus-app

A Locus-powered application using LangChain and Anthropic Claude.

## About

This project was created using `create-locus-app` and is configured to use:
- **Locus MCP** with OAuth Client Credentials authentication
- **LangChain** for AI agent orchestration
- **Anthropic Claude** as the language model

## Getting Started

Your application is already configured and ready to run!

```bash
# Run the application
npm start

# or
node index.js
```

## Project Structure

- `index.js` - Main application file with MCP client setup and sample query
- `.env` - Environment variables (credentials are already configured)
- `.env.example` - Example environment variables for reference
- `package.json` - Project dependencies and scripts

## How It Works

1. **MCP Client**: Connects to the Locus MCP server using OAuth Client Credentials
2. **Tool Loading**: Retrieves available tools from Locus
3. **Agent Creation**: Creates a LangChain ReAct agent with Claude and Locus tools
4. **Query Execution**: Runs queries that can use Locus tools

## Customization

### Modify the Query

Edit the query in `index.js`:

```javascript
const result = await agent.invoke({
  messages: [{ role: 'user', content: 'Your custom query here' }]
});
```

### Change the Model

Update the model in `index.js`:

```javascript
const llm = new ChatAnthropic({
  model: 'claude-sonnet-4-20250514', // or another Claude model
  apiKey: process.env.ANTHROPIC_API_KEY
});
```

## Environment Variables

Your `.env` file contains:
- `LOCUS_CLIENT_ID` - Your Locus OAuth client ID
- `LOCUS_CLIENT_SECRET` - Your Locus OAuth client secret
- `ANTHROPIC_API_KEY` - Your Anthropic API key

**Important**: Never commit your `.env` file to version control!

## Learn More

- [Locus Documentation](https://docs.paywithlocus.com)
- [LangChain Documentation](https://js.langchain.com)
- [Anthropic Documentation](https://docs.anthropic.com)

## Support

For issues or questions:
- Check the [Locus documentation](https://docs.paywithlocus.com)
- Contact Locus support

---

Built with Locus 🎯
