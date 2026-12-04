# Business Innovation Quest

A mobile-friendly, seven-mission self-directed microlearning app for ITE students.

## Publish with GitHub Pages
1. Create a public GitHub repository, for example `business-innovation-quest`.
2. Upload **index.html**, **style.css**, and **app.js** to the repository root.
3. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/(root)**, and save.
4. Open the GitHub Pages address shown in Settings → Pages.

## Student workflow
- Enter your name and class.
- Complete the seven missions in order, or revisit any mission using the navigation.
- Click **Mark complete** when all required answers are filled in. Mission 5 also requires four screenshots (initial and engineered AI prompt+response for each company).
- Click **Save mission as PDF**. In the browser print dialog choose **Save as PDF** (on mobile, use the browser's Print/Save to PDF option). Repeat for each mission.
- Use **Save backup** to download your answers as JSON. **Load backup** restores them on another browser/device.

## Important notes
- This is a **static app** with no server, no login and no paid API. It does **not** automatically generate GenAI responses. Students use a separate AI tool and upload authentic screenshots.
- Autosave uses browser localStorage. Clearing site data or using private browsing may erase work. Download backups regularly. Images are compressed before saving, but storage limits still apply.
- PDF creation uses the browser's built-in print-to-PDF feature, so no external JavaScript libraries are required.
- The app is a scaffold, not an automated grader. The repeat checker only catches exact text duplicates; teachers should review semantic overlaps, factual claims and quality.
- Mission 5 covers one refined solution per company, as requested in the seven-mission brief. Some full assessment guides ask for two alternative solutions per company; add that as a teacher extension if needed.
- Staff-only sample answers are intentionally not bundled with the student-facing files.

## Mobile enhancements
- Optimised for narrow iPhone and Android screens, including 320px widths.
- Horizontal swipeable mission navigation, touch-sized controls, no sideways page scrolling.
- Sticky bottom action buttons and readable 16px text fields (reduces iPhone auto-zoom).
- PDF export uses the phone browser's Print/Save as PDF flow. On iOS, use Share > Print, then save/share the PDF from the print preview.
