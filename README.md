# IGCSE Recall Run

A case study of an active-recall revision game for IGCSE Maths, Physics and Chemistry, piloted with 17 students before their Term 3 exams in 2026.

**[Read the full story on LinkedIn](https://www.linkedin.com/pulse/what-students-could-level-up-like-game-characters-my-two-year-fifac/)**

![Landing page: students pick Physics, Chemistry or Maths](1796397337260_image.png)

## At a glance

| | |
| --- | --- |
| **Problem** | Students didn't know what to revise, paper materials got lost, and feedback waited for marking |
| **Users** | Year 7–10 students and their teacher |
| **What I built** | Short recall games with instant feedback, notes one tap away, and a teacher view mapped by topic |
| **Pilot** | 17 students, before their Term 3 exams |
| **Result** | Students who practised more: +3.3 marks from Term 2. Those who practised less: −6.8. Small group, so not proof on its own |
| **Built with** | Google Apps Script, HTML, CSS, JavaScript, AI coding tools |

## It started with data

Before Term 1, I mapped my students' 2025 end-of-year results topic by topic, then gave each student scaffolded worksheets, targeted handouts and flashcards for their weak topics. Students who started below 60% gained 7.2 marks on average by Term 2 (8 of 12 went up), while the class average stayed flat (−0.5).

![Term 1 to Term 2 skill-shape maps for four students, anonymised, individual marks removed](t1-t2-maps.png)

*Blue is each student's Term 1 skill shape, orange is Term 2. Anonymised, individual marks removed.*

Paper had limits: notes got lost, and students only knew if they were right once I had marked their work. So for Term 3, I moved it to digital.

## Design decisions

- **Familiar mechanics, low cognitive load.** The game modes borrow mechanics students already know (a maze chase, a shooter, a board game, an endless runner), so their effort goes into recalling answers, not learning controls.
- **Co-designed with students.** I asked what would keep them playing. They asked for a cat game and a shooter, which became Cat Chaos and Blaster.
- **Active recall that adapts.** Questions step from Remember to Apply to Explain. Three right in a row levels up, two wrong steps back, and missed questions return in a repair round.
- **Instant feedback.** Every wrong answer shows the worked answer and a tip, with the notes one tap away.
- **Red means ask.** Topic colours gave students a specific question to bring to me, instead of "I don't know what to study."
- **Privacy by design.** Students logged in with a short name and a PIN, through a link shared only inside Google Classroom. This public case study holds no student data.

![Six of the game modes: Pac-Man, Blaster, Cat Chaos, Snakes & Ladders, Temple Run and Chalk Fighter](games.png)

## Teacher view

Every answer is mapped by topic, so I could scan a class in a minute and plan the next lesson.

![Teacher view for one Physics class: individual student scores blurred, class averages shown](topic-map.png)

*One Physics class, with individual scores blurred. Green is 80%+, amber 50–79%, red below 50%.*

## What I learnt

- The topics students found hard in the game were the same ones they found hard in the exam, so the charts were telling the truth.
- The group was small and the exams changed every term, so I can't credit the game alone. The cycle works: map where students are stuck, tailor the help, check again, repeat.
- Data doesn't tell the whole story. Sometimes a drop has nothing to do with revision, and that is when a teacher steps in, not a game.

## What's next

A new standalone version with my own question bank, short videos for the harder chapters, and a view for parents and tutors.

## Research behind it

- Roediger & Karpicke (2006), *Test-enhanced learning*: retrieval practice improves long-term retention.
- Dunlosky et al. (2013), *Improving students' learning with effective learning techniques*: practice testing rated high utility.
- Sweller's cognitive load theory: reduce extraneous load so working memory goes to learning.
