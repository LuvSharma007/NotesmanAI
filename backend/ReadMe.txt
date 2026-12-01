start worker 
npx tsx --env-file=.env src/bullmq/workers/upload.worker.ts

docker command - docker system prune -a --volumes
docker command to create a network - docker network create shared-network


security:
- Ip address is visible after configer Nginx tho
- provide the text/markdown version for AI agents

completed:
- validate file it not should be image - (done)
- refine user's query - ( done )

impovements needed for backend 
- ranking
- web search tool
- summary of the file
- chats memeory scalibility
- payment gateway
- implements chain of thoughts prompting
- apply pagination and sorting in sources also
- agent for ilovePDF Rest APIs to make PDFs

(add application monitoring Tool) - openTelementy and SigNoz


if memeory spikes 
check sparse_vector and true on_disk


impovements needed for frontend

- responsive
- autoscoll when stream
- moreVertical logo on chats in sidebar for delete , share , rename (done)
- make source fetch on mainCHat page a server component so that next js can cache it
- show skeleton of chat page 
- fixed middleware logic

------------------remember to remove it in production--------------------

1.) remove localhost from auth and auth-client
2.) remove BASE_URL for better auth 
3.) remove localhost for REDIS_HOST from env 
4.) allow only valid mongoDB atlas IP address
5.) change localhost to api in next.config becasue my container name is api
6.) uncommant advanced in auth.ts

docker exec -it <container_name_or_id> npx shadcn@latest add input

----------Pendings tasks
impoves logging
remove firecrwal API and configure URL to receive [] of URLs
frontend se MCP name bhejo
make the UI like claude 
closes the upload dialog after URL upload
remove embeddings for URLs
structured response
update the excalidraw MCP Elements live on frontend
trace tokens while embeddings
models select
local model support
grpahs knowledge base
use firecwral batch scrape and /crawl
use firecwral browser automations if needed
use deep research tools - LangChain Open Deep Research or Hugging Face Open DeepResearch
use openAI whisper for speech to text

---------done
remove delteChat , getMessage , saveMessage worker - done
usage model - done
server side events - done
using firecwral as web search -done
web search - done
using excalidraw MCP - done


integrations into NotesmanAI
- firecwral for scrapping and crawling
- exalidraw with AI so that my agent can draw visiual diagrams to explain any technial topics 
- openSource models like kimi.k2 etc
- open source deep research tools


[
 {
   name: 'read_me',
   description: 'Returns the Excalidraw element format reference with color palettes, examples, and tips. Call this BEFORE using create_view for the first time.',
   inputSchema: { type: 'object', properties: {} },
   annotations: { readOnlyHint: true },
   execution: { taskSupport: 'forbidden' }
 },
 {
   name: 'create_view',
   title: 'Draw Diagram',
   description: 'Renders a hand-drawn diagram using Excalidraw elements.\n' +
     'Elements stream in one by one with draw-on animations.\n' +
     'Call read_me first to learn the element format.',
   inputSchema: {
     type: 'object',
     properties: [Object],
     required: [Array],
     '$schema': 'http://json-schema.org/draft-07/schema#'
   },
   annotations: { readOnlyHint: true },
   execution: { taskSupport: 'forbidden' },
   _meta: { ui: [Object], 'ui/resourceUri': 'ui://excalidraw/mcp-app.html' }
 },
 {
   name: 'export_to_excalidraw',
   description: 'Upload diagram to excalidraw.com and return shareable URL.',
   inputSchema: {
     type: 'object',
     properties: [Object],
     required: [Array],
     '$schema': 'http://json-schema.org/draft-07/schema#'
   },
   execution: { taskSupport: 'forbidden' },
   _meta: { ui: [Object] }
 },
 {
   name: 'save_checkpoint',
   description: 'Update checkpoint with user-edited state.',
   inputSchema: {
     type: 'object',
     properties: [Object],
     required: [Array],
     '$schema': 'http://json-schema.org/draft-07/schema#'
   },
   execution: { taskSupport: 'forbidden' },
   _meta: { ui: [Object] }
 },
 {
   name: 'read_checkpoint',
   description: 'Read checkpoint state for restore.',
   inputSchema: {
     type: 'object',
     properties: [Object],
     required: [Array],
     '$schema': 'http://json-schema.org/draft-07/schema#'
   },
   execution: { taskSupport: 'forbidden' },
   _meta: { ui: [Object] }
 }
]