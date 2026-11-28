# Kartra API integration and MCP server: connect Kartra to ChatGPT, Claude and any AI agent

**Kartra API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Kartra account.** Kartra has no official MCP server and no ChatGPT or Claude app; its API is included with the Growth, Professional and Enterprise plans, and its Zapier connection needs API access and approval (checked 27 Nov 2026). Cotlet.dev connects your own signed-in Kartra account to any AI agent, so you ask in plain words and the AI helps you report on the week's leads, sales per product and leads per sequence, check membership access of new buyers, list affiliate commissions due and inventory the account before an export.

## What you can ask

> List the leads that joined Kartra in the last 7 days with email, tags and source, as a table I can paste into a sheet.

> Take the leads from my Facebook lead form export and add each one to Kartra with the tag webinar-fb. Show me the list first.

> Show how many leads are in each sequence and who has been in the welcome sequence longer than 14 days.

> List sales per product for this month and last month, with refunds, and name the product that dropped most.

> For each buyer of the course product in the last 14 days, show whether they have membership access and who has none.

## What course creators, coaches and consultants who run courses, memberships, funnels and email from one Kartra account ask their AI to do in Kartra

From course creators, coaches and consultants who run courses, memberships, funnels and email from one Kartra account' posts on Reddit, forums, review sites and the Kartra help center (checked 27 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| A table of this week's leads | "List the leads that joined Kartra in the last 7 days with email, tags and source, as a table I can paste into a sheet." | Weekly |
| Importing lead form leads without Zapier | "Take the leads from my Facebook lead form export and add each one to Kartra with the tag webinar-fb. Show me the list first." | When you ask |
| Leads per sequence | "Show how many leads are in each sequence and who has been in the welcome sequence longer than 14 days." | Weekly |
| Sales per product report | "List sales per product for this month and last month, with refunds, and name the product that dropped most." | Monthly |
| Course access of new buyers | "For each buyer of the course product in the last 14 days, show whether they have membership access and who has none." | When you ask |
| Affiliate commissions due | "List affiliate commissions due this month per affiliate with the payment method, and the total I owe." | Monthly |
| A whole customer history in one answer | "For leads that bought, list their purchases, tags and last email opened, so I can see the whole customer in one answer." | When you ask |
| An export checklist before leaving | "List my pages, products, sequences, memberships and lead count, and tell me which of them I can export and which I have to rebuild." | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Kartra API

Kartra has a documented API (POST app.kartra.com/api with an API key, an API password and an app ID) that its help center says is included with the Growth, Professional and Enterprise plans (checked 27 Nov 2026). With Cotlet.dev you build your own Kartra API: show your AI agent a job once in your signed-in Kartra account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/kartra

Endpoints you can build in a few minutes (none of them exists until you build it):

- `new-leads`: Leads added in the last N days with tags and source
- `sequence-counts`: Number of leads per sequence and how long they have been in it
- `affiliate-due`: Commissions due per affiliate for a month
- `lead-tags`: Add a tag to a lead after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/new-leads`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Kartra tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"kartra":{"command":"uvx","args":["kartra-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t kartra-mcp .
docker run -i --rm -e COTLET_API_KEY kartra-mcp
```

Tools: `kartra_guide`, `kartra_status`, `kartra_open`, `kartra_read`, `kartra_click`, `kartra_type`, `kartra_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install kartra-mcp        # or run it once: uvx kartra-mcp connect
kartra-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 kartra_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 kartra_agent.py status    # is Kartra ready in your Cotlet.dev account
python3 kartra_agent.py guide     # Kartra screens and sign-in link
python3 kartra_agent.py read      # open Kartra, read the page, close the browser
python3 kartra_agent.py tools     # list Cotlet.dev tools
python3 kartra_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Kartra

These are real jobs Kartra users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Kartra account.

### Leads and customers

#### Can ChatGPT or Claude give me a table of this week's leads in Kartra?

Yes. Kartra can export selected contacts to CSV from the contacts list. With Cotlet, your agent reads the leads of the last 7 days in your signed-in Kartra account and gives you a table with email, tags and source to paste into a sheet. Nothing changes in Kartra.

Ask your agent: "List the leads that joined Kartra in the last 7 days with email, tags and source, as a table I can paste into a sheet."

As an API endpoint: Yes. Save the new-leads read as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to fill your sheet.

#### How do I import my Facebook lead form leads into Kartra without Zapier?

Yes. Kartra has no direct Facebook lead form connection, and Zapier needs API access and approval. With Cotlet, your agent reads your lead export, shows you the list, then adds each lead in Kartra with the tag you choose. Nothing is added until you say yes.

Ask your agent: "Take the leads from my Facebook lead form export and add each one to Kartra with the tag webinar-fb. Show me the list first."

#### Can ChatGPT or Claude show me a whole customer history in one answer in Kartra?

Yes. With Cotlet, your agent opens the lead profiles of your buyers in Kartra and lists each customer's purchases, tags and last email opened in one table. It is a read only report, so nothing changes in Kartra.

Ask your agent: "For Kartra leads that bought, list their purchases, tags and last email opened, so I can see the whole customer in one answer."

### Sequences and emails

#### Can ChatGPT or Claude show me how many leads are in each Kartra sequence?

Yes. With Cotlet, your agent reads Marketing and Sequences in your signed-in Kartra account, counts the leads in each sequence and lists who has been in the welcome sequence longer than 14 days. Nothing changes in Kartra.

Ask your agent: "Show how many leads are in each Kartra sequence and who has been in the welcome sequence longer than 14 days."

As an API endpoint: Yes. Save the sequence counts as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### Can ChatGPT or Claude change my Kartra sequences or send emails?

Yes. With Cotlet, your agent reads your sequences, lists and tags in Kartra and drafts the email text in your wording. Anything that goes to your leads or changes a live sequence waits for you. Nothing changes until you say yes.

Ask your agent: "Read my Kartra welcome sequence and draft a shorter version of the third email. Do not change or send anything yet."

### Sales and course access

#### Can ChatGPT or Claude make a sales per product report in Kartra?

Yes. With Cotlet, your agent reads Sales and Products in your signed-in Kartra account, lists sales per product for this month and last month with refunds, and names the product that dropped most. Nothing changes in Kartra.

Ask your agent: "List Kartra sales per product for this month and last month, with refunds, and name the product that dropped most."

As an API endpoint: Yes. Save the sales report as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier.

#### Can ChatGPT or Claude check the course access of my new buyers in Kartra?

Yes. With Cotlet, your agent reads the buyers of your course product in Kartra for the last 14 days and checks each one in Memberships. It shows who has access and who has none. It is a read only check, so nothing changes in Kartra.

Ask your agent: "For each buyer of the course product in Kartra in the last 14 days, show whether they have membership access and who has none."

As an API endpoint: Yes. Save the access check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier.

### Affiliates and leaving Kartra

#### Can ChatGPT or Claude tell me which affiliate commissions are due in Kartra?

Yes. Kartra's affiliate section offers payment methods such as PayPal, bank wire or check. With Cotlet, your agent reads your affiliates in Kartra, lists the commissions due this month per affiliate with the payment method and adds up the total you owe. Cotlet does not pay anyone.

Ask your agent: "List Kartra affiliate commissions due this month per affiliate with the payment method, and the total I owe."

As an API endpoint: Yes. Save the commissions read as an endpoint in Cotlet and call it monthly from n8n, Make or Zapier.

#### Can ChatGPT or Claude make me an export checklist before I leave Kartra?

Partly. Kartra's help centre describes exporting contacts to CSV and copying site elements between pages, and shows no full account export. With Cotlet, your agent lists your pages, products, sequences, memberships and lead count and marks what its screens let you export.

Ask your agent: "List my Kartra pages, products, sequences, memberships and lead count, and tell me which I can export and which I have to rebuild."

## Questions from Kartra users

**Does Kartra have an API?**

Kartra has a documented API (POST app.kartra.com/api with an API key, an API password and an app ID) that its help center says is included with the Growth, Professional and Enterprise plans (checked 27 Nov 2026). With Cotlet.dev you build your own Kartra API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/kartra

**How do I connect Kartra to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Kartra once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Kartra API key.

**Is there a way to use Claude with Kartra?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Kartra account.

**Is there a Kartra MCP server?**

Kartra has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Kartra account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Kartra have an API or MCP server I can use for my course business?**

Kartra has no official MCP server (checked 27 Nov 2026). It has an API on the Growth plan and above, with a key, a password and an app ID from Settings, Integrations. Cotlet.dev works in your Kartra account in a browser, on any plan, with no key.

**Can ChatGPT or Claude change my Kartra sequences or send emails?**

It can read sequences, lists and tags and draft the text. Anything that sends to your leads or changes a live sequence waits for your approval.

## Find it on

- [Kartra on Cotlet.dev](https://cotlet.dev/integrations/mcp/kartra?utm_source=github&utm_medium=readme&utm_campaign=kartra&utm_content=find)
- [PyPI package kartra-mcp](https://pypi.org/project/kartra-mcp/)
- [Odel](https://odel.app/modules/cotlet/kartra)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/kartra/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/kartra?utm_source=github&utm_medium=readme&utm_campaign=kartra

Start free: https://cotlet.dev/signup?app=kartra&utm_source=github&utm_medium=readme&utm_campaign=kartra
