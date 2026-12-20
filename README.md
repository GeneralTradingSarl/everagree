<p align="center"><img src="images/01-cover.webp" alt="Everagree: a team chat on the left, the contradictions it contains on the right" width="100%"></p>

# Everagree: find where your team is planning different things

Everagree reads the **WhatsApp**, **Slack** and **email** conversations your team already has, finds the times, dates, places, quantities and names in them, and shows you where **two people are planning different things**. You decide once. Everyone confirms the same plan.

Made for people who run jobs with many hands: **event production, weddings, building works, office moves**.

[How it works](#how-it-works) · [Screens](#screens) · [What you gain](#what-you-gain) · [What is proved](#what-is-proved-and-what-is-not) · [Questions](#questions) · [Have it set up](#have-it-set-up-for-your-team) · [En français](#en-français)

> This repository shows the product in pictures. The source code is not published. The screens are real; the people and jobs in them are made up.

## The week before the job

<img src="images/02-before-after.webp" alt="The week before an event, without and with Everagree" width="100%">

## How it works

<img src="images/03-how-it-works.webp" alt="Five steps: bring, read, decide, tell, confirm" width="100%">

1. **Bring.** Drop in a WhatsApp export, a Slack export, an email, or pasted lines. Nobody installs anything or changes how they talk.
2. **Read.** Each time, day, place, quantity, price and name is found and tied to the exact sentence it came from.
3. **Decide.** When two people gave two answers, both sentences stand side by side. You keep one.
4. **Tell.** A short correction is written for each person who had it wrong. You send it where you usually talk.
5. **Confirm.** Each person opens a private link and confirms the plan. If it changes later, you see whose answer is out of date.

## The three mistakes it is built for

**Two times for the same truck.** One in the crew chat, one in the venue's Slack.

<img src="images/04-decide.webp" alt="The truck at 07:00 according to Sam, at 08:00 according to Priya, with both sentences" width="100%">

**Two people for the same task.** Either both will do it, or neither.

<img src="images/05-generator.webp" alt="Sam and Tom have each said they bring the generator" width="100%">

**A decision that someone contradicts later.** The question opens again.

<img src="images/06-open-again.webp" alt="Doors were decided at 19:00, then the client wrote 19:30" width="100%">

## Screens

| | |
|---|---|
| <img src="images/07-conversations.webp" alt="A team conversation with the sentences Everagree understood underlined"><br><sub>**What it read**, and from which words. One click sets a misreading aside.</sub> | <img src="images/08-plan.webp" alt="One plan with the state of each line and who said it"><br><sub>**One plan**, with a name behind every line. Print it or save it as PDF.</sub> |
| <img src="images/09-confirm.webp" alt="Who confirmed the plan, and who confirmed an older version"><br><sub>**Who has read the latest version**, and what changed since.</sub> | <img src="images/10-tell.webp" alt="A correction message ready to copy, and the questions nobody answered"><br><sub>**The correction is written**, and so is what nobody has said.</sub> |

<img src="images/11-phone.webp" alt="Everagree on four phones: decisions, plan, conversations, confirmation" width="100%">

## What you gain

- You stop scrolling through several chats to find who said what.
- Contradictions appear while there is still time to call someone.
- A change sent by email does not stay hidden from the people in the group chat.
- You can show the exact sentence behind every line of the plan.
- The conversations stay on your own machine.

## What is proved, and what is not

<img src="images/12-proof.webp" alt="20,000 generated conversations: 19,665 contradictions, all found, none invented" width="100%">

- **Proved on generated conversations:** 20,000 conversations written by a program in clear sentences, 19,665 contradictions in them, all found, none invented. This shows the comparison is sound, not that every real message is understood.
- **Not perfect on loose chat:** in hurried messages the built-in reader misses some sentences. You always see what it read and what it did not.
- **Not tried yet:** the optional AI reader, for messy messages and other languages, is written and tested with a stand-in, not with the real service.
- **Not yet done:** no real company uses Everagree today.

## Questions

**Does it join our WhatsApp group?** No. You export the chat from WhatsApp and drop the file in. A newer export of the same chat adds only the new messages.

**Does an AI decide?** No. Comparing is done by fixed rules, and you make each decision. The AI reader is optional and off by default.

**Which languages?** The built-in reader understands English.

**Does it message my team?** No. It writes the message, you send it.

## Have it set up for your team

<img src="images/13-offer.webp" alt="What the 500 dollar set-up includes" width="100%">

Contact me on [LinkedIn](https://www.linkedin.com/in/ismaelladjohounlou) or [Upwork](https://www.upwork.com/freelancers/~01498331f7c7800fc0).

**Built with:** Node.js, TypeScript, SQLite.

## En français

Everagree lit les conversations que votre équipe a déjà (WhatsApp, Slack, e-mail), y retrouve les heures, dates, lieux, quantités et noms, et vous montre quand deux personnes prévoient deux choses différentes. Vous tranchez une fois, et chacun confirme le même plan depuis un lien privé.

- Les deux phrases sont côte à côte, avec leur auteur et leur date.
- Si quelqu'un contredit une décision plus tard, la question se rouvre.
- Un message de correction est rédigé pour chaque personne concernée ; c'est vous qui l'envoyez.
- Le lecteur intégré comprend l'anglais. Le lecteur par IA, en option, n'a pas encore été essayé avec le vrai service.
- Installation pour une équipe : 500 $, une seule fois, sans abonnement chez moi.

Les écrans sont réels, les personnes et les chantiers montrés sont inventés, et aucune entreprise réelle ne l'utilise encore. Le code n'est pas publié.

---

WhatsApp and Slack are trademarks of their owners. Everagree is an independent project, not affiliated with them.
