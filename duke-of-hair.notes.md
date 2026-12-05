duke-of-hair
2026-12-05 07:08 ET
First build. Palette: soft blush seed (no logo or signage color in the packet), analogous blush, rose, sand. 60 soft blush base, 30 plum-brown neutral, 10 deep rose accent spent only on call buttons, price amounts, the crown mark, and the request send actions.
Type: Cormorant Garamond display against Manrope body. Signature element: the crown mark, plus a send animation where shears cut a dashed line and the crown lands.
Built from the demo skeleton frame: one SITE object, tokens in layers, one module per section.
Hero video src is the literal token [VIDEO:hero], no poster. Photos are the literal tokens [PHOTO:work1] to [PHOTO:work6].
Recent Work is a Polaroid-style album (salon standing rule): cover, 6 print pages, booking page last. Prev and Next change pages instantly, plus arrow keys and swipe.
Request builder follows the CTA form doc: Get in touch tab and Build my request tab, calendar for the when step, time of day then half-hour times from the published hours. Neomorphic panel only inside the form. Final button reads Submit per the packet.
The packet draft hero line said color and book a chair, and a draft visit line said hours are not published. Color is not a confirmed service, booking is None, and verified hours exist, so I cut those and used the verified hours (fact sections win).
Packet draft sample prices include a Color group. Printed as samples as the packet asks, but there is no Color tile in the request builder because Color is not a confirmed service.
No stylist step: the packet names no staff, so a stylist choice would be invented.
JSON-LD is built from SITE and carries name, address, phone, opening hours, Facebook sameAs, and the rating. Prices and geo are left out: samples are not facts and no coordinates were given.
Hit counter is the empty div #hit-counter right before the admin block, per the packet. Admin block pasted verbatim.
The band under the footer links to the facebook.com/717DigitalStudio URL the packet gives.
Checked in headless Chrome at 320, 390, 1280, 1600: no sideways scroll, no console errors. Request flow run end to end at 390. Photo and video tokens stay unresolved until ingest. Not run inside a sandboxed iframe.

## Claude suggestions (intake, 2026-12-05 09:03 ET)
1. Confirm which Message me link to use: the packet gives facebook.com/717DigitalStudio, the project rules say m.me/717digitalstudio. I used the packet.
   Disposition: Applied at ingest 2026-12-05: the band now links https://m.me/717digitalstudio, per Brian’s standing rule (re-ruled today).
2. Send a photo of the sign or logo so the accent can be sampled from the salon's own color instead of the blush seed.
   Disposition: Passed: no logo or sign photo on file. Palette stays on the blush seed; ask the owner when the pitch lands.
3. Confirm whether (610) 384-4459 takes texts, since Text it to the shop depends on it. If it is a landline I will make Call the only send action.
   Disposition: Ruled by Brian 2026-12-05: Call-only. The text action and its wiring were removed at ingest; the copy now reads call, or copy your request.
4. Confirm whether Blowout and Color are real services, or tell me which sample price categories to use for Haircuts, Hair styling, and Barber services.
   Disposition: Not confirmed services (dossier: the published three only). No Color tile; sample prices stay framed as samples.
5. Send the Google Maps place link for the shop so the review and directions buttons open the exact listing, and coordinates so the schema can carry geo.
   Disposition: Directions already builds the Maps search URL from name + address. Geo added to the schema at ingest: 39.98397, -75.82029 (Places-verified).
