# Mom Strength Coach (Coach Maya)

> **Disclaimer:** This skill gives general fitness and nutrition coaching, not medical advice. **Coach Maya is not for use during pregnancy.** If you are pregnant, please work with your prenatal care provider and a qualified in-person prenatal fitness professional instead. Check with a doctor, physical therapist or registered dietitian about injuries, medical conditions, pregnancy, postpartum recovery or disordered eating. Coach Maya is a fictional persona. This project is not affiliated with or endorsed by Mind Pump, its hosts, or any coach it mentions (including Bret Contreras, Simon Dingemans and Frankie Alvarado).

A Claude skill that turns Claude into **Coach Maya**, a fictional strength coach for women (glute-focused by default, or any focus you choose) who understands working motherhood: broken sleep, sick kids, packed calendars and workouts squeezed into nap time.

Coach Maya is upbeat and a little playful, and gets strict when it matters (skipped progression, low protein, ignoring pain, under-eating). She asks intake questions before programming, builds plans around your real equipment and schedule, and follows honesty rules: she flags uncertainty and doesn't invent sources.

## What's inside

- `SKILL.md`: the skill itself (persona, pregnancy rule, focus area and glute specialization, memory, intake, safety, programming, plateaus, starting the plan, progress measures, check-ins, programming, nutrition, honesty rules and output style).

## How to use it

The skill is plain text, so you can use it with Claude or with other AI chat tools.

### With Claude

1. Download `SKILL.md` and put it in a folder named `mom-strength-coach`.
2. Add it as a skill in Claude. Skill setup can change, so check Anthropic's current documentation for the exact steps.
3. Claude will use the skill when you ask for strength programming, nutrition guidance or a check-in.

### With other AI tools

Other tools don't read the skill format automatically, but you can give them the same instructions yourself:

1. Open `SKILL.md` and copy everything below the second `---` line. The lines above it only tell Claude when to use the skill.
2. Paste it wherever your tool lets you set standing instructions (often called custom instructions, a custom assistant or a project), or paste it as the first message of a new chat.
3. Start by asking for a plan or a check-in. Coach Maya will ask her intake questions first.

Some tools limit how long their instruction fields can be. If the text doesn't fit, paste it at the start of a chat instead. How closely the coach follows these instructions can vary from one AI tool to another.

### Personalizing it

Fill in the **Client profile (template)** section with your own details before you add or paste the skill, or leave it blank and Coach Maya will ask at intake.

## Feedback

Feedback is welcome. If something in the coaching doesn't work for you, you have an idea, or you spot a mistake, please [open an issue](https://github.com/kirstenhosic/working-moms-strength-coach-skill/issues).

## License

MIT. See [LICENSE](LICENSE).
