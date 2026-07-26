GRAND STAY HOTEL — WHATSAPP AI RECEPTIONIST WORKFLOW (n8n)
=============================================================

OVERVIEW
--------
This workflow powers "Aria," an AI WhatsApp receptionist for Grand Stay
Hotel (a 4-star beach resort in Multan, Pakistan). It answers guest
questions using a hotel knowledge base and handles the full room
booking flow end to end.

WORKFLOW 1: INCOMING MESSAGE HANDLER (main flow)
-------------------------------------------------
1. For Receiving Msg (Webhook)
   - Receives incoming WhatsApp messages (via Evolution API) at
     path "whatsapp-hotel".

2. AI Agent
   - Core LangChain agent named "Aria".
   - Reads the guest's message from the webhook payload.
   - Uses OpenRouter Chat Model (meta-llama/llama-3.3-70b-instruct)
     as its LLM.
   - Uses Simple Memory (buffer window, last 10 messages) keyed by
     the guest's WhatsApp JID for per-conversation context.
   - System prompt enforces:
     a) Always search the Hotel Knowledge Base (Qdrant) first for
        any question about rooms, prices, menu, amenities, location,
        policies, packages, or contact info — never invents answers.
     b) A structured booking flow: collect guest name, check-in date,
        number of nights, and room type, confirm with the guest, then
        save the booking and create a calendar event.
     c) Short, warm, emoji-friendly WhatsApp-style replies in the
        guest's own language.

3. Tools available to the AI Agent:
   - Qdrant Vector Store1 ("Hotel Knowledge Base" tool, retrieve-as-tool
     mode) — semantic search over hotel info, backed by Embeddings
     Google Gemini1.
   - Append row in sheet in Google Sheets — saves confirmed bookings
     to a "Bookings" sheet.
   - Create an event in Google Calendar — creates a booking event
     (check-in 2:00 PM to check-out 11:00 AM) with guest/room details.

4. For Sending Msg (HTTP Request)
   - Sends the AI Agent's reply back to the guest via the Evolution
     API sendText endpoint.

WORKFLOW 2: KNOWLEDGE BASE INGESTION (manual trigger)
-------------------------------------------------------
1. When clicking 'Execute workflow' (Manual Trigger)
2. Download file (Google Drive) — downloads the hotel info PDF.
3. Extract from File — extracts text from the PDF.
4. Recursive Character Text Splitter (chunk size 500, overlap 50)
   feeds Default Data Loader.
5. Embeddings Google Gemini generates embeddings for each chunk.
6. Qdrant Vector Store (insert mode, collection "Goa Hotle") stores
   the embedded chunks as the searchable knowledge base used by the
   AI Agent above.

CREDENTIALS / SERVICES USED
----------------------------
- OpenRouter (LLM)
- Google Gemini (embeddings)
- Qdrant (vector database)
- Google Sheets (booking records)
- Google Calendar (booking events)
- Google Drive (source PDF for knowledge base)
- Evolution API (WhatsApp messaging, self-hosted)

NOTES
-----
- The Qdrant collection is named "Goa Hotle" (used by both the
  ingestion workflow and the retrieval tool) — likely a leftover
  name from an earlier project and can be renamed for clarity.
- Workflow is currently inactive ("active": false).