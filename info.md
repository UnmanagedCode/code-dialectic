One AI answer often just agrees with you, so a plan or design choice goes untested. This plugin runs two workers, one for and one against, over a few rounds, and the conductor, the Claude session that coordinates your workers, then writes one combined answer. It has no page of its own in cc; a debate shows in cc's normal session pages.

![Example: the answer after two rounds, with a table of both sides and a Synthesis that names what is still open.](images/synthesis.light.webp)

## Ask for a debate on a choice

Test a plan before you commit to it. In a conductor session, type `/code-dialectic:dialecticate` with your question, or ask for a debate in plain words. A bare question does not start one. Each side must answer the other, so weak points get tested.

![Example: a conductor states the proposition a debate will test, and starts two workers.](images/debate.light.webp)

## Read each side's reply point by point

See which arguments held up and which were given up. Each reply numbers its claims, marks what it concedes, and ends with a STANCE SUMMARY: its position, concessions and open disputes.

![Example: a reply with numbered claims and a stance summary, above the prompt for its synthesis.](images/stance.light.webp)

## What it adds to cc

- A skill that runs the debate from start to finish.
- Two workers, one for and one against, each with the Dialectician role.
- Rules for both sides: restate the other side's strongest version before criticizing it, and name each concession.

## Good to know

- Both workers run without permission prompts, so they can run commands and change files on your machine without asking. They are told not to edit files, but nothing stops them.
- The default is three rounds, and you can ask for more or fewer.
- Both workers shut down when the debate ends. You can still read it under Settings, Archived.
- Workers use cc's powerful model tier, which you can change under Settings, Models, Roles.
- Each round is a full turn from both workers, so more rounds use more of your model usage.
- cc has no sign-in, and neither does this plugin: anyone who can open cc can start a debate and use up your model usage.
