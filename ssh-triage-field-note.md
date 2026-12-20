# Field note 01 · SSH authentication triage

A short decision guide for reviewing Linux authentication logs. This is an illustrative example, not a report of a real incident or a home-lab result.

## The question

Did a failed attempt stay a failed attempt, or do nearby events suggest an unexpected session actually succeeded?

## Evidence to preserve

- UTC timestamp, outcome, account alias, source alias, and authentication method when recorded.
- Host or log source and the time window reviewed. If another log is unavailable, call it a gap, not evidence that nothing happened.
- Nearby authentication and session events. Before sharing, redact identifying values consistently so the sequence remains interpretable.

## Worked example · synthetic events

| UTC | Observation | What it supports |
| :--- | :--- | :--- |
| 14:02:11 | Unknown account rejected from Source A | A failed attempt. The event alone does not identify the operator or their intent. |
| 14:04:36 | Public-key authentication accepted for an expected account from Source B | The server accepted a key for that account. Confirm the expected user and source through a separate record before closing. |

**Disposition:** Keep these events separate unless another source connects them. The accepted key does not turn an unrelated failure into a compromise. A single rejected unknown-user attempt without other indicators can be documented without declaring an incident, subject to the team’s policy.

**Escalation threshold:** Prior failures followed by an unexpected successful login to the same account, unusual privileged activity after login, or a trusted source that confirms the user did not initiate the session. Record what is observed, which explanation is still plausible, and the next check or action.

### Analyst handoff format

> **Observed:** What happened, where, and when (UTC).  
> **Assessment:** What the evidence supports, and what it does not.  
> **Next step:** One check or action that would change the disposition.
