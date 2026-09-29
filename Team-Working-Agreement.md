## Problems this document attempts to solve

- Too many meetings
- Unfocused meetings
- Ambiguity over who makes what decisions/takes lead in what areas
- Imploded sprints due to task churn
- Thorough quarterly planning stuffed into an abbreviated time frame
    - skipped spikes
- Poor inter-team communication, silos, etc.

---

### Keep it Cheap

#### Big Meetings are Expensive

We bias toward fewer, smaller meetings with a streamlined agenda and someone designated to keep us on track.

A meeting going over time is a red flag, and we should end with a 1 minute retro.

- Were we unprepared?
- Did we timebox poorly?
- Did we pigeonhole?
- Did we start late?
- etc.

#### Vote with Your Feet

Most meetings are optional.

We value meetings that are tightly scoped and in which each participant is engaged. _If a team member is not either actively contributing to the discussion or actively learning from the discussion, we encourage that team member to leave the meeting without warning. It is not rude._

#### Consensus is Desirable, but Slow

Where possible, we strive for team consensus. However, keeping everyone up to date in a given context is time consuming and usually unnecessary.

In situations where that will be too slow, the team will delegate the decision to a person or small group and trust the outcome. The person making the decision will ask the team for review of their findings as needed.

_Full team consensus should be reserved for times when there is high risk or high uncertainty._ Otherwise, we delegate & trust.

Consensus around risk; delegation for speed
### Expertise Matters

The weight of a person's opinion is proportional to their expertise in that area.

We trust, even encourage, people to take on tasks and make decisions outside their areas of expertise. In those cases, that person should seek advice from someone knowledgeable before making the decision.

### Leadership via Placed Trust

At the beginning of a project, the team manager will designate project technical lead(s), after consulting with the team if needed. The team will trust that person to make low-risk decisions (defined below) without waiting for consensus. The lead will solicit advice from other team members, based on areas of expertise.

The lead does not need to be a team member with that title. The team manager may choose someone to lead to build skills, with support from the rest of the team, including the tech lead.

### Sprints are Sacred

Sprints must be interrupted only for true emergencies. Lower priority bugs, new product requirements, planning future work, etc. will be prioritized alongside other work in the next sprint.

### Boost the Bus Factor

***No bus factor lower than 2 for longer than 1 sprint.*** The knowledge can be shared in a mini training, but we strongly prefer that a different developer pick up a related task in the next sprint for deeper cross training.

### Autonomy = Happiness

We want people to be able to work on things they care about, so we default to letting everyone choose what they work on.

In some cases, we may agree that it is in the greater good for a person to take a specific task, e.g. changing the person working on a given module to increase bus factor.

We also understand there are some things that nobody likes doing (on-call anyone?), so in those cases, we try to take turns sharing the burden.

Like doing a specific kind of work? Speak up. We can balance one another in areas that are love/hate.

### Choose the Right Medium

The author of a PR should actively advertise to the team that it needs a review.

If a conversation is starting to drag out in Slack, move to a quick meeting.

---

## Overview

In most orgs, senior leadership needs quarterly plans to enable sales to present a roadmap to customers. Engineering needs enough agility to adapt to changing requirements. We will do just enough quarterly planning to give **low/mid confidence estimates**, then tackle the risky bits first and communicate delays early.

### Workflow

**Quarterly**: PRD → DESIGN → ESTIMATE

**Sprint**: DESIGN → DEVELOPMENT → TESTING → DELIVERY

> TODO: Make this diagram visually iterative.
> 
> PRD output is list of what is in MVP. Release version breakdown. 
> Eng spec is output of design. 
> Phase EDRs are missing

### Quarterly Planning

Facilitated by the EM and limited to 1 week or less, using as few people as possible, but no fewer.

If the project has multiple technical pieces, e.g. UI, API, DB, ETL, the EM selects a lead for each piece, and each lead executes the eng spec for their piece.

#### Tasks

- Discovery/POC/spikes/UI design
- Output
    - Rough Eng spec(s)
    - Epics in Jira created for project milestones
    - Estimates: low confidence T-Shirt sizes (month of expected delivery)
- Cards do not need to be written at this point, except for known spikes.
- EM approves final plan as they must answer for the dates given.

> After an epic is committed to, all cards for that epic should be created & pointed. The detail in the cards may not be flushed out until sprint planning, but at any given time, we should be able to know the effort remaining on an epic.

> We should end every sprint with working software, ready for a mid-quarter change in direction. You know...agile-ish.

---

## Roles

### Engineering Manager

The EM must answer for any information that gets relayed to senior leadership, so makes the final call on scope, dates, etc.

### Technical Project Lead(s)

> Leads should avoid owning stories in the critical path for a sprint – stay free to coordinate & unblock others.

**Responsibilities:**

- **Coordinate**: Facilitate conversations between team, design, product, arch guild, etc.
    - Balance team direction with company architectural goals.
	    - Signal upcoming technical dependencies to arch guild
    - Ensure PRs are being reviewed in a timely manner. If not, ask a specific person or two to review.
- **Direct**: Select the work for each sprint, soliciting input from team as needed
- **Design**: Write engineering specs for work at the beginning of a quarter and refine before each sprint
- **Prevent Collisions**: Know what each member of the team is working on to keep workstreams aligned and non-overlapping.
- **Coordinate T&P Presenters** – Given that the tech lead knows what everyone is working on, they are in a good place to nudge team members toward presenting in T&P.

### Scrum Master

Team members will rotate each sprint as scrum master...because nobody wants to live in Jira.

**Responsibilities:**

- Drive story pointing – Pointing
- Run sprint meetings, keeping discussion hyper-focused & time boxed
- Groom cards ahead of sprint grooming & planning meetings
- Identify silos at the end of each sprint and use that knowledge to inform who picks up which cards during the next sprint planning.

> Does it make sense for this to be distinct from the tech lead role?

### Everyone

If someone has an open PR, that person should actively work to get their PR reviewed & merged by requesting review in the team channel, from an individual directly, or in standup directly (in order of urgency).

---

## Stories

### Pointing

We use [Fibonacci story points](https://www.atlassian.com/agile/project-management/fibonacci-story-points) and only point for the upcoming sprint, with the fewest number of people required for a **high confidence estimate**.

1. If the card creator has a solid understanding of the effort required to complete a card, they should assign story points when creating.
2. The scrum master may also do this later.
3. For cards requiring more perspectives, the scrum master should post to the team estimation Slack channel, then update the Jira issue.
    - a. Those who know a topic well are encouraged to vote. Those who do not are not obligated to vote.
    - b. The scrum master should prompt team members to vote, especially those who know a given area well. Any issues not estimated before the backlog grooming meeting fall through to the next step.
4. For any issues requiring broader discussion, the team can discuss & point in the backlog grooming meeting.

> Alternative: the person doing the work estimates the work before the start of a sprint

### Writing

Jira issues should have an Overview, Implementation, & Acceptance Criteria (example).

---

## Meetings

Meetings should generally be in the afternoon to avoid taking peak productivity hours.

### Scheduling

We generally expect team members to be online from 10am - 2pm mountain time (except for lunch of course) for collaboration & meeting scheduling.

Team members should keep their calendar up to date, blocking out both meetings & personal time blocks. We also encourage everyone to drop a note in the team channel if they will be out unexpectedly.

### Coffee

This creative exploration meeting is deliberately unstructured, in part so our other meetings can be highly structured & efficient. The goal is team building & a place for technical discussions, brainstorming, etc. that don't fit elsewhere

### Backlog Grooming

**Goal**: 30 minutes

The scrum master will prep for the backlog grooming meeting by:

- Creating the next sprint - The Grooming & Planning dashboard may be helpful here.
- Pointing any stories they can
- Ensuring individual cards are fully written (can request help from other team members to limit Jira fatigue)
- Ensuring backlog is stack ranked to the best of their knowledge
- Meeting with PM to confirm ordering (see Stack Ranking)

The scrum master will facilitate the backlog grooming meeting. It is recommended to time box the following activities:

- **10 min**: Story pointing (bottom of the estimation funnel)
- **10 min**: Individual Card grooming
- **10 min**: Stack ranking backlog

See Stack Ranking

### Sprint Planning

**Goal**: 30 minutes

The project lead & EM should have the next sprint planned in advance, the team just confirms in this meeting. This should be simply confirming stack rank and pulling the top X points into the next sprint. The engineering manager will be the tiebreaker on what goes into the sprint.

Time-boxed activities:

- **10 min**: Confirm cards in sprint & stack rank
- **10 min**: Consider dependencies between cards & ordering
- **10 min**: Adjust velocity
    - Are any team members taking PTO?
    - Holidays?
    - Any other significant time commitments?
    - Travel?

### Show & Tell

Find space in larger org meetings to showcase what this team is delivering. **We rotate presenters, sharing time in the spotlight and letting each team member's work shine.** Try to present every week to keep our team's constant delivery top of mind company-wide.

---

## Sprints

Highest risk tasks first – spikes in early sprints (Tackle the risky bits first).

- Each lead should know progress toward their milestones **at the end of each sprint**. The EM will gather this info from the lead(s) to report upward.
- Tech leads will ensure cards for the next sprint are written & groomed before the planning meeting for the next sprint. They can ask for collaboration or parallelization of the work with others if necessary (nobody wants to live in Jira full time).

---

## Stack Ranking Priorities

Ordering should generally be as follows:

1. Defects
2. Vulnerabilities
3. FedRAMP Risk Remediation
4. Divide remaining velocity:
    - 80% - Roadmap cards
        - Non-bug, customer-escalated tickets first
    - 20% - KTLO backlog