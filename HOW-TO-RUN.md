# The Road to Bethlehem - how to run it

One file: `voice-flight.html`. Copy it to the church laptop. It works offline, makes no sound, and needs only Google Chrome and a microphone.

## Before the service (5 minutes)

1. Open `voice-flight.html` in **Chrome** (drag the file onto the Chrome window). Chrome asks to use the microphone: click **Allow**. It may ask again each time the file is opened.
2. Press **O** to open the operator panel and pick the microphone in the list. Press **O** again to close it.
3. Press **F** for full screen, and put the laptop screen on the projector or TV.
4. Talk or clap near the mic: the gold meter on the left of the title screen should move. If it does not, see "If something goes wrong" below.
5. Lights on and the picture looks washed out? Press **D** for the day look. Press D again to go back to night.

**The microphone must hear the people, not the speakers.** Use the laptop's own mic, or a mic on a stand pointed at the congregation. A feed from the mixing desk only works if the desk has a microphone pointed at the room: the pulpit mic hears the host, not the church. Point it away from the PA speakers, and play no music during the game.

## Running the game

| Step | Operator | On screen |
|---|---|---|
| 1. Host explains | nothing | Title screen |
| 2. Warm-up (9 s) | **Enter** | "Тиша… / Shhh…" (the room goes quiet), then "А тепер щосили! / Now as loud as you can!". The game measures the room. Only the first time. |
| 3. Flight | nothing | 3-2-1, then the star flies. 20 gaps to Bethlehem. Messages on screen: «Тсс! Вівці сплять» (stay quiet), «Слава во вишніх Богу!» (stay loud), «Останній! Щосили!» (the last gap, loudest). |
| 4. Crash | **Enter** for the next try | "Ой! Волхви чекають / Oops! The wise men are waiting", how far we got, the church record |
| 5. Win | nothing | The stable. The host says «Христос народився!», the room answers «Славімо Його!». The screen lights up by itself when it hears the answer (press **Enter** if it does not). |
| 6. Next group | **Enter** | Back to the title screen, attempts start again from 1 |

Every failed flight quietly makes the next one a little easier (wider gaps, slower), up to a limit. A typical room wins on the 2nd to 5th try. One flight takes about a minute.

**The host's sentence:**
UA: «Уся церква керує зорею своїми голосами: голосніше - летить вище, тихіше - опускається. Волхви йдуть за зорею - доведімо їх до Вифлеєму!»
EN: "The whole church steers the star with our voices: louder and it rises, quieter and it sinks. The wise men follow the star - let's lead them all the way to Bethlehem!"

## Keys

| Key | What it does |
|---|---|
| Enter (or a presentation clicker) | Start / again / next |
| Esc | Back to the title screen |
| C | Measure the room again (the warm-up) |
| ] or + | More sensitive (the star rises with less noise) |
| [ or - | Less sensitive |
| G | Number of gaps: 12, 20 or 30 (between flights). Each has its own record. |
| D | Day / night look |
| F | Full screen |
| N | New group (attempts back to 1) |
| Shift + W | Skip straight to the finale (if time runs out) |
| hold Space | Lifts the star by hand (if the mic fails completely) |
| O | Operator panel: microphone choice, live levels, warnings, reset the church record |

## If something goes wrong

- **The star stays at the bottom however loud people are:** the mic is not hearing the room. Check the mic list (O) and Chrome's permission (padlock icon left of the address). Then press **]** a few times.
- **The star stays near the top even when it is quiet:** background noise or music near the mic. Stop the music, then press **C** to measure the room again, or press **[**.
- **Bottom-right corner says "Мікрофон чує слабко / Mic hears little":** move the mic closer to the people, then press **C**.
- **"Сигнал зашкалює / Input too hot":** turn the input gain down on the interface.
- **No time left and no win yet:** Shift + W gives them the finale.

---

# Side version: with "Silent Night"

A separate file: `voice-flight-silent-night.html`. **Everything on screen is in English** (since 18 Dec); the one exception is the call and response at the stable: «Христос народився!» - «Славімо Його!». **The same game with barriers, but the church sings "Silent Night" while it flies:** the words are on screen like karaoke and the game can play the music itself. Louder singing lifts the star, softer singing lowers it, and the only danger is hitting a barrier. The file above (`voice-flight.html`) is unchanged.

## How it goes

1. **Title screen, Enter.** The first time, a 9-second warm-up: "Let's listen to the silence", then 'Now sing "AAAAA" loudly!'.
2. **Intro, 8 seconds, nobody sings.** The game plays the music and listens to it through the mic, so that the music alone never moves the star. The star waits at the bottom. The screen says "Intro: listen, do not sing yet".
3. **3, 2, 1, sing and fly.** The words fill with gold in time with the song (Ukrainian on top, English below, the next line underneath) and the barriers come. 16 gaps by default, about one verse; **G** switches 8 / 16 / 32. The gaps are varied on purpose: some right at the bottom (a hush), some right at the top (as loud as you can), staircases up and down, and jumps from the bottom to the top. There are no pop-up phrases during the flight in this version: the top of the screen belongs to the words.
4. **Crash:** the music stops, "Oops! The wise men got lost". **Enter** starts again from the first line, with a short 3-2-1 this time.
5. **Past the last gap:** the stable and the finale, as in the main game.

**The host's sentence:**
UA: «Співаємо "Тиху ніч" і ведемо зорю голосом: голосніше - вище, тихіше - нижче. Не зачепіть хмари і дахи!»
EN: "We sing Silent Night and steer the star with our voices: louder is higher, softer is lower. Don't touch the clouds or the roofs!"

## Music or silent karaoke (key M)

- **Music on (default):** a deep organ plus a music-box tune. The voices must be clearly louder than the music at the mic, or the star will not rise. Keep the speakers moderate and the mic near the people, away from the speakers.
- **Music off = silent karaoke:** no sound from the game at all. The words still run in time (a 3-2-1, then the gold fill is the tempo) and only the voices move the star. Use this if the music gets in the way.
- **E = echo cancel:** Chrome's own echo canceller removes the game's music from what the mic hears. On a MacBook Air it removed the music completely in a 20-second test. Not yet checked: whether the music is still heard at full volume with it on, and how the voices come through. Try it before relying on it.
- The operator panel (**O**) says "The music is loud in the mic" when there is too little room left for the voices.

## Words on screen

**Load them before the event.** Press **O** and paste the words your church sings: Ukrainian in the top box, English in the second, one sung line per row, 6 rows per verse (verse numbers at the start of a row are dropped). Or drag a plain .txt file onto the game window (rows in Cyrillic go to Ukrainian, rows in Latin letters to English), or use the button "Load words from a .txt file". They are saved on that laptop in that browser. Until then the title screen says "song words not added yet", and the flight shows a row of tune dots that light note by note. If the flight is longer than the words, the words start again from the first verse.

## Extra keys

| Key | What it does |
|---|---|
| M | Music on / off (off = silent karaoke). Between flights only. |
| E | Echo cancel on / off |
| G | Level: 8 gaps (short) / 16 gaps (about one verse) / hard. The hard level is 18 barriers, a little over a minute: 16 gaps of which every second one slides slowly up and down, plus two tunnels. The first tunnel is a row of three buildings under a wide cloud: hold one steady, fairly loud level for about 2.5 seconds. The second is the hush zone: a low passage under a big cloud, where the room has to go quiet for about 2.5 seconds. Every failed flight makes the next one a little easier, and on the hard level the gaps also move less. |
| R | Record the sound: R starts, R again stops and saves. The file (`ekklesia-singing-date-time.m4a`) lands in the Downloads folder. A red "Rec" mark with a timer shows bottom right while it records. It records what the mic hears, at any moment of the game; 15 minutes at most per file. Tell the room before you record. |
| Shift + W | Straight to the stable (no record) |
| ] or + / [ or - | More / less sensitive |
| Esc | Back to the title screen (stops the music; the next start plays the full intro again) |

## If something goes wrong (song)

- **The recording has voices but no music:** echo cancel (E) is on, and it removes the game's music from the mic. Switch E off before recording if you want the music in the file.
- **A recording was running when the page was reloaded or closed:** that file is lost. Press R to stop and save before you reload.
- **The star does not rise when people sing, with the music on:** the music is as loud as the voices at the mic. Turn the speakers down, or press **E**, or press **M** for silent karaoke.
- **The star moves during the intro:** it should not. Press Esc and start again; if it repeats, tell Claude.
- **Bottom-right corner says "Audio stuck":** Chrome's sound has frozen. Check System Settings > Sound > Output, then reload the page (Cmd+R). If it stays, quit Chrome completely (Cmd+Q) and open it again.
- **The words light up a little early or late on one word:** the game guesses where each syllable falls from the tune. Lines always change on time; one word inside a line can be off by a beat.
- **Operator panel (O) says a words row count is not 6 per verse:** one sung line per row. Split or join rows until each verse has exactly 6.
