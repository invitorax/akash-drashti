RAM MANDIR WEDDING INVITATION

VIEW ON YOUR COMPUTER
1. Extract the ZIP to a folder.
2. Open index.html in your browser. Keep the assets folder beside it.
3. Tap the temple doors or select Open invitation. The central lotus
   turns, then the doors swing open onto the live temple scene. The
   scene moves forward into the full invitation cover.
4. Scroll to reveal text and event cards. Click a temple bell to hear
   it ring. Use Pause motion or Replay entrance to control the invitation
   animation.

RUN ON LOCALHOST (OPTIONAL)
Open a terminal in the extracted folder and run:
  python -m http.server 8000 --bind 127.0.0.1
On Windows, use py instead of python if needed.
Visit http://localhost:8000/ in your browser.

UPLOAD TO WEB HOSTING
Upload index.html and the entire assets folder to your host's public
web directory, keeping the folder structure. Open the site URL.
The site is static and requires no build or server-side code.

EDIT THE SITE
Edit page content, map details, and the sample event schedule in index.html.
The sample dates are 19–21 February 2027, with all event times in IST.
When editing the schedule, update the displayed dates and times and their
datetime attributes. The timer reads the datetime on the wedding-start
element. It counts down before the wedding and shows elapsed time afterward.
Styles are in assets/css and the WhatsApp RSVP number is in
assets/js/venue-and-rsvp.js.

The invitation's artwork, fonts, and audio are included in the ZIP.
The Google Maps embed, directions, and WhatsApp require internet access.
