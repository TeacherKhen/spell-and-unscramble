SPELL & UNSCRAMBLE — PREMIUM GAME PACKAGE

Files:
- index.html: standalone game (open through a local web server or host on your website)
- title-screen.png: jungle title art with a transparent clickable HTML Start Adventure hit area positioned over the artwork
- game-background.gif: 16:9 looping jungle gameplay background
- bird-sprite.webp: bird artwork extracted from the supplied Color Game spelling reference

Premium sign-in:
The page uses the existing Supabase project publishable key and checks learning_hub_memberships for plan=premium, status=active, and a null or future expires_at. Never add a service-role key to this file.

Audio:
The game includes short synthesized feedback tones. To add your requested audio files later, place music.mp3, correct.mp3, and click.mp3 beside index.html and wire them to the music/correct/click handlers. No audio files were supplied in this package.

Community:
A basic postMessage bridge is included for lesson import from the Teacher Khen community host. Confirm the exact community protocol slug and message schema with your existing launcher/validator before production deployment.

Gameplay:
- Spelling: flying bird-carried letters
- Sentence unscramble: flying word tokens
- Single-player and independent two-team boards
- Teacher challenge editor with optional picture clues
- JSON import/export (10 MB maximum)
- Responsive layout and fullscreen

Important testing note:
Test premium sign-in against your actual Supabase membership records, and test simultaneous touches on the target smartboard before publishing. The two-team boards use separate DOM elements and independent state.
