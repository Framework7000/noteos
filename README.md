<p align="center"><img src="logo.png" width="96" alt="NoteOS logo: a letter N that ends in an orange tick, over water"></p>
<h1 align="center">NoteOS: say it in Hindi, get your to-do list in English</h1>

<p align="center">A free voice to-do list for Android and the web. Talk in Hindi, Hinglish or English, and every task is written in clear English with its day and time. No ads. No account needed.</p>

<p align="center"><a href="https://noteos-todo.vercel.app/app"><b>Get the Android app</b></a> &nbsp;·&nbsp; <a href="https://noteos-todo.vercel.app/web"><b>Use it in your browser</b></a> &nbsp;·&nbsp; <a href="https://noteos-todo.vercel.app/say">What you can say</a></p>

![NoteOS on five phones: today's tasks, listening in Hindi, an urgent alarm with a shark, a friend's list and the Christmas look](screens.png)

## What you say and what it writes

| You say | NoteOS writes |
| --- | --- |
| Kal subah 8 baje papa ko call karna hai, aur haan doodh bhi lana hai | Call Papa (tomorrow, 8 am) and Bring milk (tomorrow) |
| Roz subah 6 baje running | Running (every day, 6 am) |
| Friday tak project report likhni hai | Write the project report (till Friday) |
| Call the bank on Monday at 11 | Call the bank (Monday, 11 am) |

## Why people use it

- **It hears you right.** Two small speech engines on your phone, one for Hindi and one for English, listen together and each word is written in the language you used. No internet needed, and the sound never leaves the phone.
- **It understands how you talk.** Tell it the whole story and it finds the few real tasks, with their days, times and repeats. It shows them to you before it saves them.
- **It asks for what you forgot.** If you didn't say the day, the time or the event, a small picture panel asks. "Not sure" is a fine answer.
- **It shows the month.** Long jobs are bars you can pull, so you see where work overlaps. An event gets its own colour and its work sits under it.
- **It wakes you.** An alarm on a task rings in your theme, also when the phone is locked. Urgent ones bring the shark.
- **You do it together.** Invite a friend with one link, see each other's ticks live, send a task, race for the week.
- **Your week becomes a story.** A short recap with a score and a new title every time.
- **It reads your notes.** Tasks from a photo, a PDF or a document.
- **It sits on your home screen.** Today's list as a widget, with ticks and a mic.
- **It works offline** and matches your phone with the website when you're back.
- **It looks alive.** Eight moving places whose sky follows the real sunrise and sunset, each with a small pet.

Speech is written down on the phone with [IndicConformer](https://github.com/AI4Bharat/IndicConformerASR) by AI4Bharat (MIT License) for Hindi and [a small Conformer](https://huggingface.co/nvidia/stt_en_conformer_ctc_small) by NVIDIA (CC BY 4.0) for English, both rounded to 4 bits and run by NoteOS's own engine. Hindi becomes English on your own device too, with Mozilla's open translation model.

## Install on Android

1. Open **[noteos-todo.vercel.app/app](https://noteos-todo.vercel.app/app)** on your phone and tap Download.
2. Open the file. If your phone asks, allow installs from your browser.
3. Tap Install, then Open.

Android 8 or newer. After that, new screens arrive by themselves. When there's a new app, NoteOS tells you.

**iPhone, Mac, Windows or Linux:** open [noteos-todo.vercel.app/web](https://noteos-todo.vercel.app/web) and add it to your home screen or dock.

## Check your download

Every release lists the SHA-256 of `NoteOS.apk`. All versions are signed with the same certificate:

```
cfb7c506b2e416b1ccf5ef5549344d9f46c1fb129cab066857a8659daebeeb37
```

## Help

- Something broken, or an idea? [Open an issue](https://github.com/Framework7000/noteos/issues). Issues are public, so leave private details out.
- Found a security problem? [Report it privately](https://github.com/Framework7000/noteos/security/advisories/new).
- [Privacy](https://noteos-todo.vercel.app/privacy) · [Terms](https://noteos-todo.vercel.app/terms)

This page holds the app's releases. NoteOS is made by Aryan in Jabalpur, India, and isn't connected to other apps with the same or a similar name.
