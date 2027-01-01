BAUNI & GIRAFFE — NEW YEAR WEBSITE

WHAT'S INSIDE
- index.html: the complete website (HTML, CSS and JavaScript in one file)
- Add your own music.mp3 and photos if you want to personalise it further.

RUN IT ON YOUR COMPUTER
1. Extract this ZIP.
2. Open the bauni_giraffe_new_year folder.
3. Double-click index.html. It opens in your browser.

ADD MUSIC
1. Choose an MP3 audio file that you have permission to use.
2. Rename it exactly: music.mp3
3. Put it in the same folder as index.html.
4. The visitor taps the Music button to start it. Browsers generally require a tap before audio can play.

ADD YOUR PHOTOS
The current memory panels are gradient placeholders. The easiest beginner method:
1. Put three image files in this folder, named memory1.jpg, memory2.jpg, memory3.jpg.
2. In index.html, find the three <article class="memory"> blocks.
3. Add a style attribute to each opening article tag:
   First:  style="--photo:url('memory1.jpg') center/cover"
   Second: style="--photo:url('memory2.jpg') center/cover"
   Third:  style="--photo:url('memory3.jpg') center/cover"
4. Edit the titles and captions inside each article.

EDIT THE LETTER
Open index.html in VS Code and edit the paragraphs inside <div class="letter-wrap">.
Save, then refresh the browser.

PUBLISH FREE WITH NETLIFY
1. Go to https://app.netlify.com/drop
2. Sign in or create a free account.
3. Drag the whole extracted folder (the one containing index.html, and your music/photos) onto the drop area.
4. Wait for Netlify to publish it. Copy the site URL it gives you.
5. Open the URL on your phone to test it, then send it to Giraffe on WhatsApp.

IMPORTANT
- Keep index.html, music.mp3 and your photo files together in the same folder.
- Do not share private photos or personal details you do not want publicly accessible. Anyone with the link may be able to view the site.
- Background music only starts after the visitor taps the music button, due to browser autoplay restrictions.
