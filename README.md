<p align="center">
  <img src="images/banner.svg" alt="Skillora: pick a line, learn stop by stop" width="100%">
</p>

<p align="center">
  <b>Learn to code on a metro map.</b><br>
  Each line is a course. Each stop is a short lesson. The last stop is something you build.
</p>

<p align="center">
  <a href="https://skillora-one-rose.vercel.app"><b>Try the live demo</b></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/Aminehha/skillora/issues/new?template=request.yml">Get Skillora</a>
</p>

<p align="center">
  <img src="images/demo.gif" alt="Opening the Loops lesson, fixing the code, watching the stop fill in, then seeing friends on the map" width="100%">
</p>

## The idea

Most course sites are a wall of cards. It's hard to see where to start, or how one course leads to another.

Skillora draws the courses as a metro map. You see where you are, what comes next and where two subjects meet. JavaScript crosses Web pages at **Clicks**, and Algorithms at **Sorting**. Pass a shared stop once and it counts on both lines.

## What it does

| | |
|---|---|
| **Lessons you run** | Read a short explanation, change the code, press Run. The page checks your answer and tells you what is missing. |
| **Three courses** | Web pages, JavaScript and Algorithms: 14 lessons and 3 final projects. |
| **Projects** | Every line ends with something you build, with a task list and an editor. You can add your own ideas too. |
| **Friends** | See where each friend is on the map. |
| **Notes and files** | Write a note during a lesson and find it later, next to its stop. |
| **Light and dark** | Both are designed and checked for contrast. On a phone, the map becomes three lines you scroll down. |

## Screens

<table>
  <tr>
    <td width="50%"><img src="images/map.png" alt="The course map with three crossing lines"><br><b>Courses</b>: your place on the map</td>
    <td width="50%"><img src="images/lesson.png" alt="The Loops lesson with code and its result"><br><b>Lesson</b>: read, change, run</td>
  </tr>
  <tr>
    <td><img src="images/project.png" alt="A project with tasks, code and a preview"><br><b>Project</b>: tasks beside the code</td>
    <td><img src="images/friends.png" alt="Friends shown at their stops on the map"><br><b>Friends</b>: who is where</td>
  </tr>
  <tr>
    <td><img src="images/dark.png" alt="The course map in dark colours"><br><b>Dark</b>: the same map at night</td>
    <td align="center"><img src="images/phone.png" alt="The map as a vertical line on a phone" width="46%"><br><b>Phone</b>: scroll down the line</td>
  </tr>
</table>

## How it is built

```mermaid
flowchart LR
  App["Skillora<br/>React + TypeScript"] -- "code" --> Runner["Code runner<br/>locked frame"]
  Runner -- "result" --> App
  App --> Demo["Demo<br/>your browser only"]
  App --> Server["Full version<br/>Node.js + SQLite"]
```

- **Learners' code is locked in.** It runs in a sandboxed frame that cannot reach Skillora, its storage, its cookies or the network. An endless loop is stopped after two seconds.
- **Every lesson is tested.** A real Chrome tries each one twice: the starting code must get helpful feedback, and the solution must pass.
- **The server has no dependencies.** Passwords are hashed with scrypt, sessions use safe cookies, and requests are checked and limited. Tests try to read, change and delete another person's things.
- **Friends see stops only.** Never your code, notes, files or email.

## Demo and full version

| | Demo | Full version |
|---|---|---|
| Sign-up | None | Email and password |
| Progress | Stays in your browser | Saved to your account |
| Friends | Sample people | Real people, added with a code |

## Get Skillora

This page shows the project. The code isn't here, and there is nothing to download.

If you want this design, or the full version with your own courses, [send a request](https://github.com/Aminehha/skillora/issues/new?template=request.yml). Requests are public, so please leave out phone numbers and addresses.

---

Skillora started as an exercise based on an Elzero Web School layout. This version has a new design, new code and its own lessons.

Made by [AmineDev](https://github.com/Aminehha). All rights reserved, see [LICENSE](LICENSE).
