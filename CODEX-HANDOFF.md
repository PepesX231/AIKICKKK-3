# AI KICKSTARTER 3 — Codex handoff

## Latest revision — 10 December 2026

- Full content/usability trial revision after reviewing both supplied local recordings (13:49 main briefing plus follow-up): new literal hero message, smaller peripheral logo marks, tracks with prior-cohort evidence retained, then timed three-day schedule, unified outcomes/skills, FAQ, and enrollment. Added interface.css for a consistent rounded bordered control system. Primary enrollment blue; decorative blue/boxes reduced. Day illustrations no longer masquerade as controls; explicit named day buttons open sheets. Gallery has counts, numbered selection, previous/next controls, manual slide progression and complete mobile captions. COMMAND SELECT removed from showcased examples; final2333 comparison video is unchanged.
- Schedule copy shortened and late social/bonus activities separated into an optional disclosure per the recording's attendance concern. Day summaries retain times. Core/extra rows are 6+1, 6+4 and 6+3. Existing seven route details preserved. Main hero title is visible HTML; original hidden SVG nodes retained so existing tear geometry remains compatible.
- Confirmed directly with user: 190 baht has no additional tool costs; learners with or without computers may join, but Unity/Roblox require a computer. Staff help learners catch up. Recordings were not explicitly confirmed, so FAQ does not promise replay clips. Portfolio language focuses on demonstrated work and admissions criteria; no invented admissions success story or student portfolio artifact. Official Hamster Hub project page linked for further examples; no unverified 12-month course promise added.
- Reviewed recording images and locally generated Thai transcription; used corroborated substantive portions, ignoring ASR errors and repeated end-of-file fragments. No recording was uploaded or published. Local review files and tools remain in the current chat work directory, outside this Git repository. Research references: https://www.nngroup.com/articles/clickable-elements/ ; https://www.nngroup.com/articles/flat-ui-less-attention-cause-uncertainty/ ; https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum/ .
- Verification: hero CTA fits with no horizontal page overflow at 1920x900, 1400x900, 1094x902, 1250x620, 375x812 and 320x610. Three day sheets and optional disclosure checked; route filters 3 web / 4 game / 7 total and detail expansion checked. All five skill controls selected the matching note; all seven FAQ answers expanded. Both galleries opened; next controls and item counts checked, mobile card captions clear of navigation. Keyboard focus visible on thumbnail control. Enrollment/home navigation checked, including clearing stale registration hash. TCAS at 320px has no overflow and its lower enrollment button is 218px wide / 52px tall.
- Comparison still starts after reveal, plays with sound when allowed, mutes via its control, and pauses after returning home. Both torn layers hide at full reveal and phone/hand composition remains intact. No site-code errors observed; only MetaMask extension errors appeared. Static audit: 66 local assets, three executable inline scripts, no findings. Local preview: http://127.0.0.1:5194/ . Trial revision not pushed; previously deployed af0c65f remains live.


- Logo size/clearance follow-up: increased background marks roughly 25–35%, moved TCAS above the headline to clear the rotating game/web artwork, and added short-desktop/narrow-phone placement rules. Checked 1094x902 (reported composition), 375x812, 320x610 and 1250x620; no page overflow or broken images observed. Local only; not pushed.


- Hero background logo revision: Claude, ChatGPT, Codex, TCAS70 and GTA VI as five faint scattered marks with independent scale, angle, perspective and pointer depth. Transparent cutouts/vector sources documented in img/brands/SOURCES.md. Responsive edge placement and central mask preserve headline and CTA readability; pointer events disabled and aria-hidden. Both paper layers carry the marks, with no new IDs or cloned SVG references.
- Visually checked desktop 1920x900 and 1280x720, mobile 375x812 and 320x610. No horizontal overflow or broken images; smallest CTA remains inside viewport. Confirmed both decorated paper layers disappear on reveal and complete phone/hand composition stays intact. Static audit: 66 local assets, 3 inline executable scripts, no findings. Browser errors observed were MetaMask extension connection errors only. Local revision only; not pushed.


- Autoplay follow-up: user saw a fully revealed phone at 0:00. Reveal threshold .68 was later than the now-faster paper exit; lowered to .4 while retaining the 65% video viewport check. Audible playback is attempted first; NotAllowedError now falls back to muted playback so the picture starts automatically. A trusted click on a non-control area in the comparison scene retries sound, and the explicit sound button remains available. Manual mute is preserved. Stale play attempts are invalidated on leaving the scene. Browser autoplay restrictions cannot be forced away by site code (https://developer.chrome.com/blog/autoplay/).
- Verified on a fresh localhost:5191 origin using wheel scroll without clicking: initial paused/time=0, then paused=false/muted=true/time advancing at the revealed phone. Clicking the scene produced paused=false/muted=false; explicit mute stayed muted after another scene click. Leaving the scene paused the clip. Mobile 375x812 playback and no horizontal overflow checked. This corrects the autoplay behavior missed by the prior full review.

- Full review requested and Push authorized after the final clip/schedule revision. Additional fixes: FAQ now points to the published day schedules; logo reliably returns to scroll 0; enrollment anchors explicitly scroll to registration (including repeat clicks and cloned hero layers); TCAS enrollment controls match the blue paper theme and stay on one line at 320px.
- TCAS review: reference pages were fetched again. Narrowed the 10 Nov closed-Portfolio statement to the Faculty of Business Administration, Rayong campus, as the official linked announcement states; explicitly identified the innovation route as robotics with specific eligibility. Removed the flood/exam-delay claim that the linked source did not substantiate, replaced with project/eligibility guidance and corrected the source label. Existing deadline references remain linked; individual program eligibility must be checked in the university announcement.
- Verification: six main-page viewports (1920x900, 1400x900, 1250x620, 862x900, 375x812, 320x610) had no page horizontal overflow and the hero CTA fit. Five desktop skill selections and five mobile selections worked; mobile note followed selection and hand stayed hidden. Two galleries opened with 3 web / 4 game slides; three day dialogs opened with 7/10/9 rows and no content overflow. Route filters returned 3 web / 4 game / 7 total, and all seven route details expanded; all eight FAQs expanded. Enrollment and return-home navigation were checked. TCAS page checked at 1400, 375 and 320px.
- Static audit found 61 local referenced assets with no missing files, duplicate static IDs or broken internal anchors; all executable inline scripts parsed; 12 dynamically selected gallery media files exist. The final comparison file contains an audio track. LINE enrollment, the playable itch.io example and Hamster Hub returned HTTP 200. Only MetaMask extension connection errors were observed in browser logs, with no site-code errors observed.

- User supplied Downloads/final2333.mp4 and explicitly approved applying the proposed Day 1 schedule from the lower screenshot. The other screenshot reports a 20% signup rate; treat that as user-provided feedback, not a verified analytics metric or a public marketing claim.
- Comparison video now points to img/v/comparison-final2333.mp4 (19,790,753 bytes, 1080x1920, 36.3 seconds, SHA-256 9473688947B9AB14BF39ACDCA41ED70B70D279489EAE1446969AC11113A881BF). Source and project copy hashes match. Previous draft preserved as an unused asset. Existing reveal/visibility/sound behavior retained.
- Day 1 now has seven rows: 18.30–19.00 check-in; 19.35–20.05 icebreaking; 20.05–20.25 game tools and Antigravity IDE; 20.30–21.15 advanced AI with speaker and listed tools; 21.20–22.00 Prompt Engineering/idea/design; 22.00–22.10 idea presentation; 22.25–23.00 house games/movie/competition. Removed the opening/house-assignment row and after-23.00 work row, as absent from the approved proposed schedule. The 19.00–19.35 gap is retained exactly as supplied, not filled with invented activities.
- Browser checked the new video on desktop and mobile: metadata readyState 4, initial paused at time 0, advancing playback with muted=false after reveal, object-fit contain, pause after leaving the scene. Revised schedule opens and displays on desktop and 375x812 mobile with no page horizontal overflow. Browser extension MetaMask logged connection errors unrelated to site code.
- This revision is local only; no new Push authorization yet. Previous tear fixes through 730803e are already deployed.

## Latest status — 9 December 2026

- Hand regression fix after b98859d deployment: enlarging the phone removed the space reserved for the arm, and the old 30–48% mask hid most of the forearm. Restore scene space based on phone width, preserve full phone size, and fade only the last 12% of the arm. At <=1000px narrow the arm to 112% and reposition it so it stays inside the screen. Keep hero at one viewport while allowing the comparison scene to scroll through the whole arm; calculate tear and video reveal timing using the sticky travel distance.
- Verified revealed-scene geometry at 1400x900, 1250x620, 862x900, 375x812 and 320x610: arm left/right inside viewport, bottom clear of scene clipping, no horizontal overflow, phone widths unchanged (408/263/379/326/222px). Visually checked desktop phone-to-wrist and full forearm, mobile phone-to-hand and full arm-to-next-scene. Clip remained paused on initial hero and paused after leaving the video. No console errors observed. Local only; not pushed.
- Future visual changes must review the complete composition and adjacent scene transitions, including decorative assets and clipping, rather than only the control being edited.

- Latest refinement: darker blue torn-paper controls with layered edge shadows and a pressed state; enlarged plain 190 retained. Supplied Downloads/AIKick3_NoAIvsAI_Draft11.mp4 has the same SHA-256 as the project clip.
- Comparison clip has autoplay disabled initially and starts at time 0. Playback is attempted with sound only after the hero tear reveals the phone and at least 65% of the video is within the viewport. If audible autoplay is blocked, the button says เล่นคลิปพร้อมเสียง and a click starts audible playback. Leaving the scene or hiding the tab pauses it; re-entering resumes. Reduced-motion users start explicitly.
- Browser verified paused/time=0 on initial hero, audible click playback, advancing playback after re-entry, and pause when returning to scroll 0. Mobile had no horizontal overflow and no console errors were observed. This refinement is local only, pending a new explicit Push it.

- Prior hand-clearance and supplied comparison-video changes were pushed to both main and gh-pages at 3585229. GitHub Pages deployment succeeded and the live HTML and 15,128,871-byte video returned HTTP 200.
- New local revision: blue enrollment, gallery and detail controls with clear borders and shadows; plain contrasting 190 with no black badge; substantially larger phone; explicit sound toggle that unmutes and plays on click. Pause the comparison when it leaves view.
- Browser checked at 1400x900, 1250x620, 862x900, 375x812 and 320x610: no horizontal overflow; phone fits within the comparison viewport. Gallery and day-detail buttons open their dialogs. Sound toggle produced muted=false, paused=false and readyState=4. No console errors observed.
- These new button/phone/audio changes are local only. The user has not issued another Push it for this revision. Earlier local-only statements below refer to the previous revision and are superseded by this status.

Updated 2026-12-08 (Asia/Bangkok). Read this before editing.

## Start here

- User: Pepes / ชมน์ปภพ. Communicate in concise, clear Thai.
- Repo: https://github.com/PepesX231/AIKICKKK-3
- Live: https://pepesx231.github.io/AIKICKKK-3/
- Base reviewed: main 75b977fbe0845a4bb288801db5c2c029c32cf91c. At review time main and gh-pages index.html matched.
- This working branch: codex/hand-clear-text. It contains a local fix to the pointing hand overlapping the skills explanation, plus this handoff. It has NOT been pushed or deployed.
- Local project folder is a complete Git worktree with assets. Open this folder in Codex to continue with the local branch and full Git history available through its parent repository.
- Current request: fix the pointing hand covering the skills explanation; use Codex; transfer the project context to Codex.
- The assistant is already Codex. No separate Codex task/automatic conversation-import endpoint is available here. This handoff transfers the working context without pretending that another session received it.

## Product and audience

AI KICKSTARTER 3 by Hamster Hub. Camp dates shown are 11–13 December 2569 (2026), price shown 190 THB, enrollment through LINE https://page.line.me/jkm4247u?openQrModal=true . Two tracks: Web and Game. Primary audience is Thai high-school students, particularly M.5–6 who want portfolio projects, including beginners and students with existing projects. Parents may fund enrollment.

Core intent: help students make a working website or playable game prototype with AI in three days, understand their own decisions and contribution, and continue developing/documenting the work for a portfolio. Do not promise university admission or that every course output meets every admission criterion.

## Latest approved content intentions

These are intended content goals; they are NOT all implemented in this order yet.

1. Hero: immediately understand the camp, what can be created in three days, see relevant examples, and know how to explore or enroll. Desired thought: I want work of my own like this.
2. Choose Web / Game + real student work: identify what the visitor wants to create, see relevant examples and believe someone starting like them can do it. Show author, starting skills, time spent, personal contribution, real demo where available, demonstrated skills and how to discuss the project in a portfolio. Only publish details supported by the team.
3. AI level / readiness: understand current starting point, whether they can begin, and what the camp will help them do.
4. Without AI vs with AI: show how using AI well supports ideation, experimentation and creation using examples with explicit comparable conditions. Explain student decisions and understanding, not just attractive output.
5. Three days + mentors: visualize thinking, building, getting stuck, receiving feedback and presenting. Show daily progress, support and realistic end-of-camp scope.
6. Routes: confidently choose a path matching the intended project. Explain prerequisites, tools, learning and output; details may open progressively.
7. Enrollment: decide fit/value, see price, dates, format, inclusions, possible extra costs, terms, payment/confirmation and joining steps.
8. FAQ: address remaining practical concerns such as beginner readiness, equipment, missing sessions and help.
9. Separate TCAS page: show how to develop the project and explain personal skills/process in a portfolio; link to applicable official criteria. Current page is primarily deadlines, so this intent remains to be developed.

Keep copy short, scannable and easy to paste into Discord. User disliked dense paragraphs, huge tables, excessive arrows and decorative repetition. Use a clear headline and one idea per visual focus. Do not keep rewriting an agreed brief when asked to acknowledge it.

## Actual current page

- Fixed top brand / enrollment button; mobile sticky enrollment bar; back-to-top button near registration.
- .rip#top > .stage is the sticky hero/VS sequence. Hero is cream paper with small ransom-letter AI KICKSTARTER 3, large ทำผลงาน, alternating Game/Web paper cards, ใน 3 วัน tape, dates and enrollment CTA.
- #vs.layer.under is under hero, revealed by a paper tear. A phone and arm frame the comparison slot. The user supplied AIKick3_NoAIvsAI_Draft11.mp4 and it is now embedded locally as img/v/no-ai-vs-ai-draft11.mp4. Current slogan says ใช้ AI = ได้เปรียบในรอบพอร์ต. The video content is user-supplied, not independently validated comparative evidence.
- #level: ทักษะที่โคตรจำเป็น. Five skill steps with a dynamic example note. It is presently a skill-benefits ladder, not a visitor self-assessment.
- #tracks: two polaroid-like cards with cycling real project videos, daily steps, expected output and full-screen galleries.
- #incamp: three days on a paper/cork-board-style scene and connecting path; opens dialog.sheet #sh-1, #sh-2, #sh-3.
- Seven Routes (#tabs/#panel) are nested INSIDE #sh-1. They are not a standalone visible section on the main page.
- #register: orange paper; marionette hand/strings enrollment button; 190 THB and LINE; TCAS link.
- #faq: eight expandable questions. Footer explains generated illustration vs real screenshots and no university co-organization.

Differences from intended sequence: examples come after skills; mentor identities absent; Routes hard to discover because nested; student starting skills/contributions incomplete; price inclusions/extra costs/confirmation journey not fully explained.

### Comparison clip update

User explicitly requested embedding the supplied draft into the phone screen. Source Library ID libfile_be698fe494dc8191b35024a9cbc01ecc, filename AIKick3_NoAIvsAI_Draft11.mp4. Project copy img/v/no-ai-vs-ai-draft11.mp4 is 15,128,871 bytes, 1080×1920, duration 22.5 seconds. Original is preserved.

Native video controls allow play/pause, sound and fullscreen where supported. Video starts muted, loops and plays inline; autoplay is disabled when reduced-motion is requested. Phone video uses contain to avoid cropping text. Browser verified readyState 4 and advancing playback, screenshot on desktop and mobile 375×812, no horizontal overflow or console errors observed. This update is local only, not pushed or deployed. Retains previous hand fix.

## Five skill steps — preserve wording unless requested

1. ใช้เครื่องมือให้ตรงกับงาน
2. ฝึกประหยัดเงินและ Token
3. สร้าง Skill สำคัญ ผลิตผลงานคุณภาพ
4. ฝึกเรียนรู้และเสริมแรงร่วมกับเพื่อนๆ (+ได้เพื่อนด้วยนะ)
5. ทดสอบกับผู้ใช้จริง

Desktop: example note beside steps; cycles every five seconds until interaction. A pointing-hand sticker indicates selected step. Mobile at <=860px: note moves below selected step and hand is hidden. Restore/repair examples rather than removing them.

## Current hand fix

Problem: .ptr was 110–160px wide and rotated -43 degrees. Its transformed bounds extended into #lvnote and hid the title/body.

Fix in index.html:
- .ptr width now clamp(60px,5.4vw,76px).
- .lvgrid desktop gap now clamp(100px,10vw,144px), providing a dedicated gutter.
- aim() computes rotated hand bounds, aligns its center with selected step and clamps its right edge to 18px before the note.
- Re-aim when the hand image loads as well as resize; reposition immediately on resize so the hand does not animate across the note while columns reflow.
- Keep the pointing animation, all five examples and mobile behavior.
- Validation performed with the local site in the browser: desktop 1400×900 all five selections clear the note; short desktop 1250×620 and near-breakpoint 862×900 clear the note after resize. No horizontal overflow detected in these checks.
- Mobile 375×812 visually checked: hand hidden, example follows selected step, text visible, no horizontal overflow. No browser console errors observed during checks. Reduced-motion behavior was preserved in source but not separately exercised in this fix.

## Real student gallery content

Web gallery claims examples completed in three days at AI Kickstarter 2:
- World Events Globe — สกาย. Interactive 3D globe with country history timeline.
- WORDFILL — ทีม Evo. English word combat game, login and leaderboard.
- Melody Duel — เฟท. Karaoke solo/duel and audio settings.

Game gallery:
- ai city — kaka. Roblox city exploration.
- Element Royal — เฟื่อง. Roblox elemental survival, skills/buffs and rising lava.
- เกาะลอยฟ้า — ต้นน้ำ. Unity 3D exploration/scoring. This title is provisional per prior handoff.
- COMMAND SELECT — Unity FPS with movement/combo/boss. Actual play link https://pepess1.itch.io/comand-select . Preserve exact URL spelling.

Student names, starting skills, authorship and time claims require team confirmation; do not fabricate missing biographies. Other than COMMAND SELECT, current galleries mainly show videos rather than outbound playable demos.

## Seven Routes and their scope

Web
1. Ragnarok ฝั่งเทพเจ้า (UX/UI): idea and Must/Nice/Cut; AI setup, Node/MCP/Skills; layout/theme/flow; animation/interaction/responsive; deploy/test.
2. Ragnarok ฝั่งมนุษย์ (Project to the World): problem/UI/flow; setup; prompts/scope/MVP/plan/Skill.md/backend; Git/GitHub/auth/database/deploy/pitch; testing.
3. Website: Production Route: pitch intro/gameplay/business; visual design; product storytelling/publishing/contact; animation/interaction/responsive.

Game
4. 3D Unity Beginner: Unity/Antigravity/MCP setup; idea/storyboard/system list; MVP/map blockout; details/light/sound; build/present.
5. Medieval 2D Unity: Rank E setup; D references/storyboard; C MVP; B polish; A demo; S itch.io publish.
6. Roblox Class: agent/MCP setup; references/concept/storyboard/presentation; prototype/test/publish/present.
7. Game Design: inspiration/idea/goal; core mechanic/game loop/playtest; level/UI/game feel/showcase/publish.

## Three-day schedule in current source

Day 1, Friday 11 Dec
- 18.30–19.00 check-in
- 19.00–19.30 opening/houses
- 19.35–20.05 icebreakers
- 20.05–20.25 tool installation, Antigravity IDE
- 20.30–21.15 AI tools, Skill, prompts, sub/multi-agent, MCP, Codex/Claude
- 21.20–22.00 project idea/design
- 22.00–22.10 idea presentation/staff feedback
- 22.25–23.00 house activities
- 23.00 onward optional work/Unity with support

Day 2, Saturday 12 Dec
- 13.00–14.00 interface/tools/components/tilemap/lighting
- 14.10–14.30 map activity
- 15.00–16.00 track lessons
- 16.00–18.00 MVP/work, assets/light/sound
- 18.00–18.30 optional progress presentation
- 19.00–19.25 boss event
- 19.30–20.30 quests with support
- 20.35–21.00 personal work/consultation
- 21.00–21.30 crossover storytelling activity
- 21.35–23.00 house activities

Day 3, Sunday 13 Dec
- 14.00–17.00 finish work/progress feedback
- 15.00–15.10 final boss
- 17.00–17.30 presentation coaching
- 17.30–18.00 mentor debugging/readiness
- 18.00–19.55 capture project clips/rehearse
- 20.00–20.30 showcase, two teams per house, up to two minutes each
- 20.40–21.00 closing
- 21.00 onward university/project discussion, optional itch.io publication
- 22.00 afterparty

Schedule contains provisional details. FAQ still says detailed times will be announced, despite detailed dialogs. Reconcile with organizer, never invent a confirmed format/location.

## Visual and interaction requirements

- Current direction is collage/zine paper, cream/black/orange with blue accents. Torn fibers, tape, rough edges, paper lettering and halftone cutouts.
- Distinct scenes that connect smoothly with layers and meaningful scrollytelling. User dislikes repeated full-page BG, muddy/blurred BG, rectangular seams and obvious cuts.
- AI KICK label small above main promise. Remove obsolete เส้นทาง TCAS hero. ใน 3 วัน must feel like attached tape.
- Images must relate to current Web/Game camp; old portfolio boards should not be reused blindly.
- Flat illustration / paper stickers preferred over glossy 3D mascot appearance. Real work remains real work; decorative generation must not replace proof.
- Motion should reinforce the message and reading direction. Avoid purposeless floating objects.
- Preserve crumpled-paper dialog opening/closing animation; fix bugs rather than replacing with generic modal motion.
- Do not remove content when asked to improve it. Change display/layout without silently changing assets.
- Keep responsive behavior and prefers-reduced-motion support.

## Implementation map

- Static HTML/CSS/JS, no build step. index.html holds main site, styles and scripts. tcas.html is separate.
- img/h paper assets and stickers; img/c paper texture and hand; img/v video/posters; img/w work images.
- Fonts Chakra Petch, IBM Plex Sans Thai, Kanit, Sriracha loaded from Google Fonts.
- Helpers $/$$; RM reduced-motion query; IntersectionObserver visibility flags; requestAnimationFrame loops.
- layoutHeadline/setCard/swapFrame: headline and alternating card.
- buildRoute/routeAt/tickRibbon: ribbon path and timing.
- layoutTear/setTorn/ripFrame/foldFrame2: hero tear and fibers.
- foldFrame has an intentional early return; do not assume legacy transition code is active.
- drawRoad/roadFrame: path between camp-day stops.
- geo/openFx/shut: paper-ball dialog animation. Uses timeouts to finish instead of waiting indefinitely for .finished when tab is hidden.
- ROUTES array generates tabs/details; FAQ array generates accordion.
- .trk-list JSON holds cycling video metadata; galleries use native dialog and carousel.
- Do not put filter:drop-shadow on text-bearing rotated track buttons; prior Chrome text disappearance.
- Do not use String.replace replacement strings containing $$; they collapse to $. Use callback replacement or split/join and assert exact match count.
- CSS is layered with overrides. Check final computed style and all breakpoints before editing.

## Enrollment and TCAS cautions

Enrollment currently leaves the page for LINE. No built-in checkout/payment-confirmation system. Outstanding facts: price inclusions, external AI/software costs, recordings/access, cancellation conditions, mentor names and final event format/location.

tcas.html currently presents selected deadlines for KMITL engineering, KMUTT and KMUTNB, sources and an update date of 6 Dec 2569. These dates have NOT been independently revalidated in this handoff. Before publishing changes to admissions claims, check official program announcements; deadlines/requirements differ. No promise that all programs remain open or will accept this project. The camp is not co-organized with those universities.

## Earlier references and how to interpret them

- Original reference https://www.hamsterhub.co/portcamp . Old PortCamp dated 4–6 Dec 2569 with Portfolio vs Project tracks. Its old curriculum, price promotions and output promises are historical, not current AI KICK 3 facts.
- Old TCAS-1-3.md and its (1)/(2) copies have identical old camp content. Do not reintroduce มา 3 คน เหลือคนละ 90 บาท.
- Old HANDOFF-AI.md describes PortfolioCamp and a different repository. Do not use it as current deployment instructions.
- Most recent user attachment กหห.txt is the previous AI KICKSTARTER 3 handoff, stating base 5232524. Current reviewed base is newer, 75b977f.
- Two Dec 4 MP4 attachments: this work uses the transcript typed by the user, not a newly verified transcription of the media. Key instructions: change to Web/Game and 11–13 dates; larger important type; explain audience/results/three days thoroughly; use meaningful images; plan comparison video showing AI-enabled creation. Claims about comparative competition performance are not verified proof.
- Supplied curriculum screenshots map to the seven Routes above. An orange-covered part of the Game Design screenshot was unreadable and must not be invented.
- Sales-page references explored: https://threejs-journey.com/ , https://schoolofmotion.com/courses/animation-bootcamp , https://www.learnui.design/ , https://www.masterclass.com/classes/gordon-ramsay-teaches-cooking , Maven course pages. Useful patterns: tangible outputs, credible teachers, student proof, clear inclusions, readiness, terms and direct enrollment. No conversion-rate claims were verified.
- An AI persona review simulated M.5 beginner, time-constrained M.6, and experienced student. It was not real customer research. Main hypothesis: show output and student contribution earlier; demonstrate readiness/help; state realistic three-day scope.

## Work and deployment rules

- User most recent handoff preference: do not push until explicit "Push it", one authorization per push. Current request authorizes local fix and Codex handoff, not deployment. Keep changes local.
- Do not remove original hand or skill examples to solve overlap.
- Preserve reversible changes and inspect Git status before committing. Never overwrite another contributor's work.
- Validate desktop 1400×900, mobile 375×812, short desktop 1250×620, and near 860px breakpoint. Check all five steps and no hand-note intersection. Check console and reduced-motion when relevant.
- Existing deployment model: main and gh-pages branches. Only when explicitly authorized, fetch and check both branch histories before fast-forwarding. Verify live content after deployment.
- No code change or complete responsive validation should be represented as deployed until actually verified.

## Next Codex action

The hand fix has been validated and will be committed locally with this handoff. It is not deployed. Further structural changes require the user to choose them. Do not silently reorder or redesign the page while fixing the hand. Before any later deployment, re-read the user's latest instruction and verify branch state.
