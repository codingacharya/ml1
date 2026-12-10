ML THEORY ACE - mobile app package
==================================
Upload EVERYTHING in this folder to the ROOT of your Vercel (or Netlify) project:

  index.html              the app
  manifest.webmanifest    app name + icons
  sw.js                   offline support
  vercel.json             correct headers for Vercel
  icons/                  app icons
  libs/                   Bootstrap, jQuery, highlight.js, KaTeX maths (so the app works offline)

INSTALL ON A PHONE
  Android (Chrome): open your site -> tap the yellow "Install App" button
                    (or menu -> Install app / Add to Home screen).
  iPhone (Safari):  open your site -> Share -> Add to Home Screen.
  Do not open the link inside WhatsApp / Instagram / Telegram - open it in Chrome or Safari.

UPDATING LATER
  Replace the files, and change  const VERSION = "v15"  in sw.js to "v8" (any new value),
  so phones pick up the new version.

REAL APK (optional)
  Go to pwabuilder.com, enter your site link, choose Android, download the package.

LEARNING PATH (new)
  Every topic now follows: Theory > Math > Derivation > Algorithm > Code > Visualize > Quiz > Apply.
  Progress is saved on the device (localStorage). Add content in index.html:
    DERIV["Topic title"]  = [["explanation","LaTeX"], ...]     (derivation steps)
    ALGO["Topic title"]   = ["pseudocode line", ...]           (algorithm)
    QUIZ["Topic title"]   = [["question","correct","wrong","wrong","wrong","explanation"], ...]
    VIZMAP["Topic title"] = "gd" | "sig" | "norm" | "km" | "knn" | "poly" | "roc" | "perc"

NEW SYLLABUS (Units I-V)
  The sidebar now follows the new syllabus. Topics that already have notes are placed in their unit;
  syllabus items without notes yet appear as "upcoming" (grey). Earlier extra topics are under
  "Beyond the Syllabus". To add notes for an upcoming item, add a topic with exactly that title to the
  topic list; it moves into place automatically (see the SYL block in index.html).

UNIT I ADDED
  14 new Unit I topics (ML process, well-posed problem, data types, EDA, data quality, model selection,
  cross-validation and bootstrapping, lazy vs eager, bias-variance, regression and clustering metrics,
  improving performance) are now in the app with formulas, worked examples, quizzes and demos.

UNIT II ADDED
  8 new Unit II topics (feature transformation and construction, SVD, relevancy and redundancy, selection
  process and approaches, joint/conditional probability and Bayes' rule, distributions, multiple random
  variables and the central limit theorem, Bayes classifier and multiclass) with formulas, worked
  examples, derivations, quizzes and a new Central Limit Theorem demo.

UNIT III ADDED
  7 new Unit III topics (introduction to regression, multiple linear regression, polynomial regression,
  maximum likelihood estimation, classification model and learning steps, distance measures, kernel trick)
  with formulas, worked examples, derivations, pseudocode, quizzes and demos.

UNIT IV ADDED
  5 new Unit IV topics (unsupervised learning introduction and comparison, applications, clustering and
  its types, k-Medoids, hierarchical clustering) with formulas, worked examples, derivations, pseudocode,
  quizzes and demos.

UNIT V ADDED (SYLLABUS COMPLETE)
  6 new Unit V topics (artificial neuron and activation functions, introduction to deep learning,
  representation learning, case studies: image recognition, email spam filtering, online fraud detection).
  All 77 syllabus items now have notes; earlier extra topics stay under "Beyond the Syllabus".
