These lists won't be ever be 100% matching with the script. Viewing the script's source code is how you can view everything. These lists are updated occasionally.

# AI Agents

(As of 1.6.6)

> Over 100+ agents detected and warned about, including integrations you cannot block

* cursor
* claude
* claude pr
* devin ai
* copilot PR/SWE/CLI
* codex
* replit
* gemini assist bot
* gemini
* coderabbit AI PR
* cubic-dev AI PR
* breken-ai (an LLM service disguised to commit like a human) see: `https://github.com/BloopAI/vibe-kanban/discussions/3474`
* ampagent
* opencode agent
* paperclip
* roomote cloud
* roomote ai
* autogpt
* firecrawl ai
* capy ai
* greptile ai pr
* factorydroid ai
* openhands ai
* ouroboros agent
* leeroo coder
* ellipsis agent
* ellipsisdev
* compozybot
* google jules
* rtBot
* entelligence ai pr
* commandcode
* devsy ai pr
* codeflash ai
* kilocode
* builderio
* loveable ai
* qodo ai pr
* qodo-oss pr
* lia ai
* kiro agent
* continue ai
* aikido pr
* cline cloud
* sourcery pr
* adal cli
* trae agent
* aether pr
* freebuff ai
* tambobot
* tambobot cloud
* charliecreates pr
* charliehelps ai
* sisyphus ai
* askmanu
* pullfrog pr
* openclaw cloud
* clawsweeper cloud ai
* clawsweeper bot
* roboclaw
* linear code pr
* linear code cloud
* what the diff pr
* codeant pr
* ecctools
* fineai pr
* amazon q
* dosubot pr
* dosubot
* deepsource pr
* codefactor pr
* crgpt
* zippy
* bito agent
* bito pr
* sweepai
* ctonew
* codesmith
* baz pr
* devlo AI
* speakeasybot
* speakeasy ai
* ozagent
* warp agent
* warp factories pr
* aider chat
* junie agent
* augmentbot
* rp1bot
* charmcrush
* supersetbot
* sazabi pr
* detailai
* graphite pr
* herdr akbash
* herdr kangal
* smithery
* codex connector pr
* kimi agent
* macroscope pr
* codaban
* evlogAI
* ironclaw worker
* mentatbot pr
* posthog ai
* shellyai
* codebuff ai
* mistral ai
* pochi agent
* kody ai pr
* minmax ai

> the PR versions are bots that work explicitly on pull requests.
> their code is genAI, but can only be initiated by a pull request, wherever/whatever that origin might be
>
> all of the above agents use genAI regardless of PR or not. Only genAI/LLM/GPT agents are allowed on this list.

# genAI Recomp Based Modules

(as of 1.5.21)

* psxrecomp
* ps3recomp
* ps2xrecomp
* ps2xruntime
* ps2recomp
* recomp-ui
* snesrecomp
* nesrecomp
* cdirecomp
* xboxllr
* gbrecompiled
* xboxlle
* smsggrecomp
* segagenesisrecomp
* gbarecomp
* gbrecomp
* ndsrecomp
* xboxrecomp
* NWiiRecomp
* vbrecomp
* apple2recomp
* vic20recomp
* model2recomp
* model3recomp
* zxrecomp
* macrecomp
* gmrecomp
* systemes3recomp
* lindberghrecomp
* psp-web-recomp
* ps2-web-recomp
* wiicompiled
* moderngekko
* switchrecomp
* switch2recomp
* gamerecomp
* linuxrecomp
* gititdoneboi/enhanced-cosmo, notnout/enhanced-cosmo
* digows/cosmo
* sp00nznet/pcrecomp
* sp00nznet/netrecomp
* tomoeko/recompcore, aharonahdoot/recompcore, expansionpak/recompcore, specialk/recompcore

## Game specific modules

* snowboardkids2-decomp
* snowboardkids-decomp
* smstrikers-decomp
* mscharged-decomp
* hm64-decomp

# File Markers

> I will no longer be updating this list, it will always be a partial list moving forward.   
> We detect over 50+ different fingerprints; it's pretty much impossible to keep the lists 1:1 anymore.
>
> Feel free to check the code, unless someone has a better idea of how to keep this list auto-updated.

* CLAUDE(.local).md
* GEMINI(.local).md
* INSTALL_FOR_AGENTS.md
* SKILL(S).md
* CURSOR.md
* LLAMA_CPP_VERSION
* .superpowers
* .codex
* .hermes
* (.)skills
* .claude
* .cursor
* .agent(s)
* .chatgpt
* .kiro
* .clinerules
* .qoder
* .devin
* .serena
* mcp
* .opencode
* (.)openclaw
* openclaw.mjs
* .windsurf
* (.)mcp.json
* (.)coderabbit.y(a)ml
* (.)cubic.y(a)ml
* (.)kimi(-code)
* (.)kilo(code)
* .playwright-mcp
* .fleet
* .air
* (.)openai
* .langgraph_api
* (.)langgraph.json
* .om(c)(p)
* .pi
* .promptflow
* .abstra
* (.)paperclip
* .herenow
* AGENTS.local.md
* agenthistory.json
* (.)graphify
* .orca
* orca.y(a)ml

Objects marked as `(...)` are checked both with and without the contents of the `...`.

> **NOTE**: `AGENTS.md` is only detected if multiple other file markers are already present.

The presence of two or more of these files/folders is a redflag.

The presence of one file (`AGENTS.md` is not considered as per above), is a warning.
