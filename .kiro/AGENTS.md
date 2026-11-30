# aiRPG-seattle-dungeon-crawl

- `main` holds todo skeletons. answers live on the solution branch. floor 8 answers leaked onto main once and were reverted (6c211b0); before a push check that floor files on main are still skeletons
- python with uv, strands agents sdk, bedrock nova 2 lite `us.amazon.nova-2-lite-v1:0` in us-west-2. floor 8 uses the agentcore cli (node 20)
- tests: `pytest` per floor, `vitest` for the web interface
- character canon: Cordula, Barnaby, Gertie. keep them consistent with the canon brief
- art comes from the Meta Muse tools in `~/writing`; the sprite quota key has failed before
- the companion site is in bryan-chasko-com: open issues and pull requests there, their team merges
- `.kiro/` was local only before; only `AGENTS.md` is committed now, briefs stay untracked
