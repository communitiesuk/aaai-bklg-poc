---
title: Agent-led workload management (working name "backlog")
status: in-progress
date: 2026-12-16
---

# Agent-led workload management (working name "backlog")

## Problem

The team has a long history of tracking its workload in spreadsheets, Jira
boards, GitHub issues, Trello and similar tools. Each needed manual upkeep, and
the upkeep was not kept up. So each went stale, lost the reasoning behind
decisions, and gave stakeholders a poor view of the workload. The upkeep fell
mostly to technical team members, as toil that demoralises people whose main
job is building things.

As part of its Target Operating Model work, the team wants to explore a
practical alternative: an agent-led way of onboarding, assessing, prioritising
and surfacing the projects it works on. Agents do most of the upkeep, and
people concentrate on decisions.

Not all toil can be avoided. The aim is to cut it sharply and to move what
remains away from builders, not to eliminate it.

## What we've covered

### Shape of the system

- **Projects and the backlog are separate repos.** Each project has its own
  repo and its own proj-site (`../proj-site`). The backlog is a repo with its
  own site.
- **A project gets a repo once it needs to hold version-controlled
  information.** In a myelin world that includes its own decisions, not only
  its products.
- **Projects register with the backlog.** The backlog keeps metadata about
  each project, chiefly its status.
- **The backlog should derive state rather than have it entered.** Where it
  can, it reads what projects already produce (commits, ADRs, plans,
  weeknotes, site entries), so builders do not maintain it. Some inputs cannot
  be derived, such as new ideas, stakeholders' views of value and the scoring
  criteria. People supply these, mostly people whose job is deciding.

### Statuses and transitions

- The examples so far are `idea`, `assessable`, `assessed`, `prioritized` and
  `in-flight`. None is final.
- The model also needs exit states, such as `rejected`, `frozen` and
  `completed`.
- Moving between statuses is a human decision. The backlog keeps track of what
  information each decision needs.
- The examples mix two kinds of status. Some are the result of a human
  decision (`prioritized`). Others are readiness states that an agent could
  work out (`assessable`, meaning the information needed to decide is
  present). This distinction may be useful: agents own readiness, and humans
  own transitions.

### Who decides, and how

- **Committees of managers and builders make transitions.** A decision is
  therefore made in a meeting. That suggests a cycle: agents get candidates
  ready before the meeting, the committee decides, and agents record the
  outcome afterwards.
- **Builders, managers and stakeholders may all explore ideas with agents.**
  Decision records can derive from those conversations.

### Two audiences, two surfaces

- **The site** is read-only. It is for stakeholders and managers who want to
  know the current state of the team's workload.
- **The tool** is agentic tooling that runs on a clone of the backlog repo,
  probably a set of skills packaged like proj-site's tile. It gathers
  information at each stage, checks whether a project is ready for a decision,
  scores projects against criteria and records committee decisions. It handles
  the data updates and the git and GitHub work, so the people deciding do not
  have to. The site rebuilds from whatever lands.
- **At first, a technical committee member operates the tool** for the
  committee. Risk: this puts some toil back on a technical person. A measure to
  watch: the operator's effort per committee cycle stays small (run a few
  skills before the meeting and one after it, with no hand-editing of backlog
  data).

### Options considered for the decision interface

- **Agent as clerk:** an agent builds a pre-meeting decision pack, then drafts
  decision records from meeting notes for a committee member to approve.
- **Interactive decision page:** ruled out. The site is read-only and
  stakeholder-facing, not the tool.
- **Pull request as ballot:** cheap to build, but it puts non-technical people
  in GitHub.
- **Conversational recording:** low friction, but accountability is weaker.

The decision that the tool runs on a clone and is operated by a technical
committee member fits best with the clerk model. Nothing is decided yet.

### Name

"Backlog" usually means work nobody has started, but this covers work in
flight and the decision points too. Alternatives raised:

- **portfolio:** the established term (project portfolio management, stage
  gates), though it may read as corporate PMO language.
- **pipeline:** stresses that work moves through stages.
- **register:** stresses the record of what exists.

## Open questions

1. **The status model.** Which states and transitions exist, including exit
   states? Which are human decisions and which are agent-derived readiness
   states? Can a project move backwards, for example from `frozen` back to
   `prioritized`?
2. **What each transition needs.** What information and criteria does each
   decision require? Do they come from the TOM work, or are they defined here?
3. **Scoring.** Which criteria, and who sets them? Are scores advisory input to
   the committee, or do they carry weight in the decision?
4. **Where transition decisions live.** In the backlog repo (a portfolio
   decision log), in the project's repo (part of the project's own history), or
   in one with a link from the other?
5. **Where ideas live before they have a repo.** Does the backlog repo act as
   an incubator until an idea needs its own repo? What triggers that move?
6. **How the backlog reads project state.** Options include a registration file
   per project pointing at its repo, reading proj-site's `site/project.yaml`,
   using the GitHub API, or a combination. What does a project have to do to
   register, and how little can that be?
7. **Relationship to proj-site.** Does the backlog site reuse proj-site's build
   (Hugo, tile, adapters), or is it built separately? Could proj-site's
   "coming next" adapter or weeknotes feed the backlog?
8. **The committee rhythm.** Cadence, membership, quorum, and how a decision is
   confirmed before an agent records it.
9. **Name:** backlog, portfolio, pipeline or something else.

## Next steps

- **Draft a candidate status model.** List states and transitions, mark each as
  a human decision or agent-derived readiness, and include exit states. Most of
  the other open questions depend on this, so it is the best next discovery
  session.
- **Collect criteria from the TOM work.** Find out what information and
  criteria the TOM work already expects for starting, prioritising and
  stopping work, to inform open questions 2 and 3.
- **Talk to likely committee members, both managers and builders.** Ask what
  they would want in a pre-meeting decision pack, and how they would want to
  confirm a decision before it is recorded.
- **Review proj-site for reuse.** Check `site/project.yaml`, the
  upcoming-work adapters and the core build, to see what the backlog could read
  from projects or reuse for its own site.
- **Pick a working name** before the first ADR, so artefacts and the repo name
  agree.
