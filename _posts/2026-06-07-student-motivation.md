---
layout: post
title: "your students' motivation is your problem"
date: 2026-06-07 09:00:00 -0700
categories: [Teaching]
tags: [teaching, bootcamp, training, motivation, curriculum, management]
---

First year, I gave a cohort a full week with no assignments — build whatever you want. By Wednesday the room looked like a waiting room.

Students recognize it when I describe it. Most have sat in one.

I spent a long time thinking that was a them problem. It took a few cohorts to figure out it was mine.

---

I.

Three conditions produce durable motivation: autonomy, cohesion, and competence. All three are necessary.

A student with high competence and no cohesion grinds in isolation until they stop. A student with strong cohesion and no competence coasts on goodwill without growing. A student with autonomy and competence but no cohesion starts treating class like a job they're overqualified for.

Disengagement looks like someone typing, still in the room, mentally somewhere else.

---

II.

The waiting room I built in week one was an autonomy failure. I gave them complete freedom and no structure, and autonomy needs something to push against.

"Build whatever you want" sounds generous until you realize that generating constraints from scratch is a separate skill, a hard one, and I hadn't taught it.

What worked was a constrained brief with fixed quality requirements and open feature scope. Something like: this API exists, it doesn't do X, build a CLI that does. Test coverage above 80%, automated pipeline, interactive and non-interactive modes — fixed. What the tool does, what data it manages, who the imagined user is — theirs. The quality bar gave their choices weight; the open feature scope gave them something to own. Neither alone would have done it.

---

III.

Cohesion gets almost no attention in curriculum design because it looks social rather than instructional. A rubric can grade a deliverable and it can't grade cohesion, so cohesion doesn't get designed, even by instructors who believe it matters.

A student whose commits block three other people is in a different psychological situation from one working alone. The one with teammates doesn't slack off on the PR when others are waiting for it. You can tell students to "act like it's a real company" and it doesn't work. Real stakes come from real dependencies: a commit that breaks someone else's work, a review someone responds to, an issue that someone else closes.

I ran cohorts like small engineering organizations. GitHub organizations with teams, pull request reviews done in front of the group, async updates.

The students who formed what I started thinking of as specialization nodes — the one who went deep on testing, the one who cared about the CLI experience, the one who got into database design — had the highest cohesion in the room. They had something to offer that nobody else had. Other students sought them out. You can't produce that directly. You produce the conditions and let it form. Or you don't, and you wonder why everyone feels interchangeable.

---

IV.

Douglas McGregor's Theory X says workers dislike work and have to be controlled and measured. Theory Y says they'll self-direct if the conditions exist. Autonomy, cohesion, and competence together produce volition — Theory Y, but treated as a design requirement rather than a belief.

Most bootcamp instructors believe Theory Y. Their curricula are Theory X. The structure rewards submitting things on time, producing the right output; when a student struggles, you scaffold until they produce the deliverable. The deliverable is always the point. Theory X with a friendly tone.

And it produces students who follow instructions well and freeze without them. Which is the situation waiting for them on day one of a job, where the backlog is full of vague tickets and the senior dev is in a meeting.

When you evaluate students individually on artifacts, you get students who optimize for artifacts. They copy when stuck rather than ask, because asking reveals a gap and the gap affects the grade. They avoid hard problems because hard problems look bad before they look good. These are rational decisions.

I measured throughput of work, evaluated teams rather than individuals, made the shared artifact the unit of accountability. If the team shipped the feature, they did well. If a PR broke the build, the team fixed it together. This is harder to grade. It produces developers who can work with other people.

---

Most of what gets called a motivation problem in technical education is a design problem.

The students didn't build that room. I built it and called it freedom.
