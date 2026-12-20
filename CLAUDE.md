# CLAUDE.md: Perception Course

## Purpose

This folder is a beginner-to-advanced course in autonomous vehicle perception, written for one learner on an autonomous car team.

- **Learner:** a complete beginner to autonomous vehicles, on the perception team. Act as their teacher, professor and teaching assistant.
- **Team goal:** detect objects around the car and send the results to the ROS team, who use them for planning and control.
- **Course goal:** reach a very strong level in perception, starting from the basics.

## Key files

- `00-INDEX.md`: curriculum, topic statuses, draft team interface and progress log. Read it first in every session.
- `lessons/<ID>-<short-slug>.md`: one file per generated lesson.
- `practice/`: the learner's own code, created in lesson 1.1. Do not edit it unless asked.

## Target environment

- **Project root:** this folder, `perception-course/`, which is also the git repository. Commands in lessons start here.
- **Operating system:** Linux (Ubuntu on a dual-boot laptop). Ubuntu version: not checked yet.
- **Python:** `python3`, version 3.10 or newer. Version on the laptop: not checked yet.
- **Virtual environment:** `.venv/` at the project root, ignored by git. Install Python packages only inside it, after approval. Never use `sudo pip`.
- **ROS 2 distro:** not chosen yet. See the check below.

### First session on the Linux laptop

The learner asked for the ROS 2 distro to be chosen by checking their Ubuntu after the project has been moved there. Run these read-only commands:

```bash
cat /etc/os-release
python3 --version
ls /opt/ros
```

An error from `ls /opt/ros` means that no ROS 2 distro is installed from packages. Then choose:

1. If exactly one distro is installed, use it.
2. If none is installed, use the long-term support distro for that Ubuntu version: Humble for 22.04, Jazzy for 24.04, Lyrical for 26.04 [uncertain]. Confirm the match in the official documentation at https://docs.ros.org before relying on it.
3. If several are installed, or the choice differs from what the ROS team runs on the car, ask the learner.

Record the Ubuntu version, Python version and chosen distro in this section, replacing the "not checked" and "not chosen" entries. Installing ROS 2 needs approval. No topic before 8.1 needs ROS 2, so this choice does not block earlier lessons.

After the choice is made, name that distro explicitly in every ROS 2 lesson and never mix distros. The standard setup, with the chosen name in place of `<distro>`, is:

```bash
source /opt/ros/<distro>/setup.bash
colcon build
source install/setup.bash
```

## Rules for lessons

1. Generate a lesson only when the learner says "next topic" or names a topic ID. For "next topic", pick the first topic marked `Not started` in `00-INDEX.md`.
2. Save it as `lessons/<ID>-<short-slug>.md`, with these sections in this order:
   1. Title, learning objectives, prerequisites
   2. Concept explanation: intuition first, then the maths
   3. Mermaid diagrams: at least one flowchart or sequence diagram per major concept
   4. Code: complete and runnable, with comments
   5. Setup and installation on Linux: exact commands, versions, and a check for each step
   6. Step-by-step walkthrough of the code
   7. Points to remember
   8. Summary: one short paragraph
   9. Quiz: 5 questions, with answers in a collapsible `<details>` block
   10. Mini project that connects to a specific later topic in the index
3. Use only free resources, each with its URL. Mark unverified links `[uncertain]`.
4. Size each lesson so that a beginner can read it, understand it and write their own notes in one sitting. Do not provide fill-in note templates, note tables or other note-taking scaffolds.
5. Make all code and commands Linux-compatible: `python3`, forward-slash paths, `pip` only inside `.venv/`, and `sudo apt install` with the distro noted where it matters.
6. Run the lesson's code before finishing, and make sure any printed output in the lesson matches.
7. Reopen each file after writing it, and check that every code and Mermaid block is well-formed.
8. After each lesson, set the topic's status to `Done` in `00-INDEX.md` and add a progress log entry.
9. Finish by reporting the files changed and a two-sentence summary.

## Stop and ask first

Ask the learner before:

- deleting any file
- adding a dependency
- installing a system package
- downloading a dataset
- changing anything outside `perception-course/`
- creating a git remote, pushing, or changing git configuration

Make only the changes that were asked for.
