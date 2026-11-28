# Shahashi-Futsal 
shahshi futsal and football academy

A small dynamic website starter with a C web server and a responsive HTML, CSS, and JavaScript front end.

## Included features

- Academy home page with programs, coaches, story, testimonials, FAQs, and contact details
- Program cards loaded from the C server, with Football/Futsal filters
- Weekly training schedule loaded from the C server
- Animated photo carousel, scroll reveal effects, stat count-up, moving marquee, and interactive testimonials
- Free trial registration and contact forms with browser and server-side required-field checks
- Submitted registrations and enquiries appended to CSV files in `data/`
- Responsive mobile navigation and layout

## Run on Windows

Install a C compiler such as MinGW-w64. Open PowerShell in this project folder and run:

```powershell
gcc server.c -o academy-server.exe -lws2_32
./academy-server.exe
```

Then open <http://localhost:8080> in a browser. Stop the server with Ctrl+C. If port 8080 is already in use, change `PORT` near the top of `server.c`, rebuild, and use the new port in the browser.

Open the project folder (the folder containing `server.c` and `public/`) in VS Code, then use **Terminal → New Terminal** to run the commands above. Opening `public/index.html` directly with a `file:///` address previews the layout, but the live program list, schedule, and form submissions need the C server running.

## Run on Linux or macOS

```sh
cc -std=c99 -Wall -Wextra server.c -o academy-server
./academy-server
```

Open <http://localhost:8080>. Run the program from this project folder so it can find `public/` and write to `data/`.

## Personalize it

- Replace GoalLine Academy, sample coach profiles, contact details, and the sample location wording in `public/index.html`.
- Change the programs and weekly schedule in `server.c` (`programs_json` and `schedule_json`).
- Replace the sample photo URLs in `public/styles.css` with photos you have permission to use.
- The sample program names also appear in the trial booking dropdown in `public/index.html`; keep them aligned when editing programs.
- View signups in `data/registrations.csv` and contact messages in `data/enquiries.csv` after the first submission.

## Before using this for a real academy

This compact server is for a local demo or learning project. It handles one request at a time and does not include HTTPS, administrator accounts, spam protection, database backups, or consent/data-retention workflows. Before putting it on the public internet, use a production-grade web server and hosting setup, add secure access for enquiries, and configure privacy and data handling for your location. The example email and coach details are placeholders.
