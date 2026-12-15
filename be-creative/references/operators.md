# Operators

Use section 1 for the first three candidates in Step 3. Pick two or three moves from section 2 to reach different ground. Use section 3 before pitching alternatives. Leave the examples behind.

## 1. The Draw

A roll gives a source, a register and an audience role. Take one entry from each column independently. Read 0 as row 10.

**With randomness available**, sample three distinct digits for each column. Read across the columns for each roll. For example, this prints three rolls in order.

`python3 -c 'import random; print(*zip(*(random.sample(range(10), 3) for _ in range(3))))'`

**Without it**, use this deterministic spread. Take the last three words of the user's brief in order, split on whitespace. For fewer, repeat from the start until you have three. Use the last digit of each word's character count, punctuation included. That's roll one. For each of the next two rolls, advance Source by 3 rows, Register by 4 and Role by 7, wrapping past 10. A single four-letter word gives (4,4,4), (7,8,1), (10,2,8). Each column visits three different rows even with one word.

| Row | Source | Register | Role |
|---|---|---|---|
| 1 | someone with a stake in the outcome | deadpan | overhear |
| 2 | a promise somebody could break | tender | help |
| 3 | a ritual or social misstep | gleeful | judge |
| 4 | accumulation or repetition | indignant | discover a secret |
| 5 | something already under way | eerie | resist |
| 6 | a property of the material | exuberant | make |
| 7 | a place and what it permits | blunt | be a guest |
| 8 | an absence or refusal | mischievous | recognise yourself |
| 9 | a local expression or double meaning | wistful | anticipate the next beat |
| 10 | a collision of scales or tempos | proud | decide when it's enough |

**Make the roll tangible.** Source supplies a detail that shapes the work. Register changes the delivery. Role changes what someone notices, feels or does. Write the moment that proves each. If removing a column makes no difference, try the combination again.

- A listener can judge two versions by ear. A visitor can discover something without hunting for it. Try a mental role before adding a control.
- Try the register in timing, scale, distance, touch or omission. A deadpan delivery might hold a beat too long in a comedy. In a busy tool it might give an extraordinary result the same terse treatment as the ordinary one.
- Never charge someone extra effort, delay or embarrassment on every use to keep a joke alive. Test the idea once for discovery and once for fluency.
- If a cue conflicts with STAYS, translate it first. If still incompatible, move just that column to the next unused compatible row. When a column itself is fixed, keep it and vary an open choice in its place. Record the substitution. Mere discomfort earns no reroll.
- The Draw supplies possibilities. Give a candidate from outside the table the same chance to win.

## 2. Operators by obstacle

### Every idea is a nicer version of the usual thing

- **Break a rule of the form.** List five unwritten conventions. Delete the one holding up the most, then repair everything that falls over. *A cookery show stops where the dish goes wrong. The next cook starts there.*
- **Change the noun.** Name the unit everything is organised around. Replace it and follow the consequences. *A calendar built around handovers needs an overlap and a way to tell who's waiting.*
- **Aim at what everyone puts up with.** List the small indignities of the category. Skip the ones competitors already advertise about. Give one that's left your most valuable space.
- **Take away, double up, tie together.** Remove an assumed part. Give one part a second job. Link two things that never affected each other. *A ticket that folds into the seat plan. A lullaby that loses a note each time round.*
- **Move it up a level.** Try a message as an event, a service or a rule. Translate the gain back to the requested format.

### It's abstract or could be about anyone

- **Describe it without its own words.** Explain what the subject does in the world using no category nouns or industry terms. Build on the strangest accurate sentence.
- **Follow one person through one day.** Find three moments with a time, place, object and action. Try the least photogenic as the opening.
- **Borrow the subject's behaviour.** Find how it keeps time, fails or decides. Make that govern the work. If all you've done is depict it, try again.
- **Use their words.** Collect practitioners' shorthand, complaints and forms of address. Find what the language lets people leave unsaid. For a particular culture, study who gets to speak, in what order and to whom.
- **Start with a property.** Pull a familiar unit apart into weight, grain, interval, pressure, direction. Vary one until the material does something unexpected. Save the accident and see if you can make it happen again.

### It's clever but cold

- **Find who loses.** Name a person and what they lose if this doesn't exist. Let the audience meet the cost before anyone explains it.
- **Be the thing.** Speak as the subject in the first person for ten lines. What is it tired of, proud of, afraid of? Pick the line that changes who you're addressing.
- **Say what the category won't.** Write the sentence a competitor would be afraid to print. Keep as much as is true and fair.
- **Be funny on purpose.** Write twenty jokes. Cut the ones you can see coming, the ones that need explaining and the ones that punish the audience. Try playing the funniest line straight or letting the picture disagree with it.

### Two demands pull in opposite directions

- **Do both at full strength.** Separate the opposites by time, place, scale or audience, or find one device that needs both. *Formal and rude can share an immaculately typeset contract in which every clause is an insult.*
- **Make the limit the idea.** Take the constraint literally. *No actors, so the film is told by the rooms after everyone has left.*
- **Push one ratio until the genre changes.** Try ink to empty space, talk to silence, huge to tiny, still to moving. Compare both extremes.
- **Tie your own hands.** Add a limit you can check. Try one typeface, one room, no adjectives or only questions. Remove the limit and see which discoveries hold up.

### Good start, nowhere to go

- **“If this is true, what else is true?”** Take the premise three steps further. Let each consequence create the conditions for the next.
- **Start at the end.** Open on the payoff, proof or wreckage. Work backwards to what could have caused it.
- **Plant and pay.** Bring back one small detail changed. Check the opening again once you know what it needs to prepare.
- **Hold one thing still.** Keep one gesture, phrase, frame or rule fixed and change everything around it sharply. The audience starts reading the differences.
- **Hand over the last step.** Leave the audience a gap, decision or gesture that completes the piece. Keep essentials explicit.

### All the ideas are cousins

- **Collide two fields, literally.** Pick an unrelated field. Write three rules it runs on, including how it fails. Apply one at full strength. *Tennis umpiring meets a debate in which either side can demand an instant replay of the exact words.*
- **Fuse two traditions.** Choose two with opposed values. List what each refuses to do. Find the form that satisfies both refusals.
- **Find the double reading.** Look for an image, word or sound that means one thing up close and another across the whole piece.
- **Change who has the brief.** Give it to someone who would hate it, a trade that has never had to be liked, a seven-year-old or the person who cleans up afterwards.
- **Draw a card.** Cut the part you're proudest of. Make the mistake the subject. Say it to one person. Do it with no words. Do it only with words. Let it go on too long. Make it smaller.

## 3. Making directions that really differ

1. Put the finalists side by side. Give each a different source, register and audience role wherever open. If one is fixed, name a replacement axis and show its effect.
2. Hide the titles and descriptions. Compare the rough versions at the same two points, first contact and a routine moment. Can you tell which is which by what happens?
3. Swap their peaks. If the parts still fit, the structures are too close. Take the weaker one back to a different source.
4. Read only the Retells. If the audience does the same thing for the same reward in all of them, the rolls have changed only the labels.
5. For variations within one approved direction, hold the common idea still. Make each variation answer a different open question in the brief.
