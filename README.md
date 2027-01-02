### **Hi, I'm Jagat Jeevan 👋**

[Blog](https://jagatjeevan.vercel.app/)

A Frontend Engineer, based out of Bangalore, India.

I love learning and sharing knowledge. My github account is full of small attempt for the same.

## Courses

Courses are written as Markdown and are separate from the blog content:

```text
courses/
  <course-slug>/
    course.md
    chapters/
      01-<chapter-slug>.md
```

The course file's YAML frontmatter supplies `title`, `description`, `level`, `audience`, `useCases`, `avoidCases`, `outcomes`, and `references`. Optional heading fields (`outcomesHeading`, `useCasesHeading`, `avoidCasesHeading`, `chaptersHeading`, and `referencesHeading`) and `sandboxName` keep course-specific UI copy in the course data. Its Markdown body introduces the course. Each chapter file uses frontmatter for `title`, numeric `order`, an optional `description`, and an optional external `tryItUrl`; the Markdown body contains the lesson.

The site generates `/courses`, `/courses/<course-slug>`, and `/courses/<course-slug>/<chapter-slug>` from these files. Select chapter text to open the comment action, then submit the note to save it. Closing the drawer before submission discards unsaved changes. Use the persistent Notes button to view comments on highlights in this chapter or across the course. Comments link back to their chapter and highlighted passage. Highlights and their submitted comments are stored in the browser's local storage and are not synced between devices.

## SVG diagram authoring skill

Use the `/svg-diagram-authoring` skill to create a responsive, accessible, standalone SVG for a course roadmap, workflow, or other flow diagram. Describe the steps, decisions, branches, and loops, and specify the desired output path. For example:

```text
/svg-diagram-authoring
Create a workflow from request intake through validation to human review.
Show separate approved and revise paths, with revise looping back to validation.
Save it as public/courses/my-course/diagrams/review-workflow.svg.
```

For course diagrams, save SVGs under `public/courses/<course-slug>/diagrams/` and reference them in `course.md` or a chapter with ordinary Markdown image syntax and descriptive alt text:

```md
![A workflow moves from request intake through validation to human review, then follows approved or revise paths.](/courses/my-course/diagrams/review-workflow.svg)
```

The skill creates the SVG directly using the shared visual conventions; there is no separate generator command or data format.

## Blog authoring skill

The workspace includes a `/blog-authoring` skill at `.github/skills/blog-authoring/SKILL.md`. In Copilot Chat, invoke it with the source URLs and any topic, audience, or title guidance:

```text
/blog-authoring https://example.com/guide https://example.com/reference
Write a practical post for frontend developers about the shared topic.
```

The skill checks the sources, writes an original and code-focused explanation, includes references, and saves the post as `content/<slug>.md` using the blog's existing front matter (`title`, `date`, `description`, and `tags`). It avoids unsupported claims and reports sources it could not access.
