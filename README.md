MigraMap

MigraMap is a free web tool that walks users through a question tree to help
narrow down the possible causes of a headache or migraine, so they can
describe their symptoms more clearly before a doctor visit.

Developed by Isabella Van Slooten.

This is not a diagnosis. It's meant to help someone put their symptoms into
words before they talk to a physician.

What it does

The tool asks a series of yes/no and multiple choice questions in six
layers: screening, primary vs secondary, pain, symptoms, pattern, and
triggers. At the end it shows a short ranked list of possible headache
types, a plain language description of each, and a printable summary card
titled "what to tell your doctor."

If someone answers in a way that matches an emergency red flag, such as a
sudden thunderclap headache, fever with a stiff neck, headache after a head
injury, or new weakness, numbness, confusion, or vision loss, the tool
stops the questions and tells them to seek emergency care. There is also a
button on every question that jumps straight to that emergency screen.

A few answers, like new headaches starting after age 50 or headaches that
keep getting worse, are not emergencies but are flagged as worth a prompt
doctor visit. Those show up as a note on the results page instead of the
emergency screen.

Tech

It's one HTML file. No frameworks, no build step, no backend. Routing is
done with the URL hash. Fonts load from Google Fonts. Nothing the user
types is sent anywhere or stored, it all stays in the browser.

Files

index.html holds everything, markup, styles, and the app logic.

How results are scored

Each answer adds points toward one or more headache types, migraine,
migraine with aura, tension type, cluster, medication overuse, or possible
secondary headache. Whichever types score highest get shown, ranked, with
a bar showing relative match. This scoring is a simplified heuristic based
loosely on ICHD-3 criteria, not a validated diagnostic tool. It's the part
a physician reviewer should look at most closely before this goes public.
The logic lives in buildQuestions and TYPES inside the script tag.

What's left before a real launch

Medical review by a licensed physician or neurologist. Double checking the
source links on the resources page. A small beta test. Then the public
launch.

Disclaimer

MigraMap does not diagnose anyone and is not a substitute for seeing a
doctor. Sudden severe headache, headache with fever and a stiff neck,
headache after a head injury, or new weakness, numbness, confusion, or
vision loss all mean seek emergency care right away.
