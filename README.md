Automation and Records Systems Devlog

A working journal of the systems I build, how they are put together, what breaks, and what I change afterwards.

Who I am

Matthew Akolade. Criminology and Security Studies graduate, Federal University Oye-Ekiti. I build automation and integration systems for businesses in the US, UK and Africa, and I research how criminal justice organisations keep records so those records still hold up when someone goes back to them later.

The two sides are the same work. One pays for the other.

What this repository is

Notes, architecture, and lessons from real builds. No client data, no credentials, no customer names, no system identifiers. Where a project is under contract, it appears here only as structure and approach, never as content.

Areas of work

Workflow automation. n8n and Make.com builds connecting CRMs, payment processors, messaging platforms and databases. Lead capture, follow-up sequences, document collection, reporting that assembles itself.

Messaging systems. WhatsApp Business API and SMS agents built on Twilio and n8n, including systems that answer enquiries and route them without a person at the keyboard. Working knowledge of the twenty four hour customer service window and Meta template approval, which is the part most builds get wrong.

CRM and data. Zoho CRM, Airtable, Supabase, PostgreSQL. Migrations between systems, data cleaning, and integration where records must not be re-entered by hand in two places.

Web and platform. WordPress, Shopify, React and Node builds. Client sites, SaaS platforms, internal tools.

Records and evidence integrity. Ongoing research. Append-only storage, change logs tied to identity, preserved originals, scoped credentials, chain of custody and chain of integrity. Built on interviews with serving and retired practitioners rather than literature alone.

Research in progress

I am interviewing practitioners in policing, corrections, forensics and security about one question: how a record survives the gap between what gets captured and what holds up when it is challenged later.

What the interviews have shown so far:

Agencies with funded case management systems consider this solved. Originals are retained, copies can be hashed, and the record has not been successfully challenged in court.

Agencies without them face a different problem entirely. The issue is not altered records but absent ones. A statement written on paper and lost in a move. A file in one officer's drawer who then transfers out. A complaint recorded on a form that was never filed. Integrity controls assume a record exists, and nobody audits an absence.

The most practical answer given to me, for a jurisdiction with no budget: everything in one central location, strict controlled access, chain of custody maintained by hand, until software can be afforded. Separately, a signed and notarised affidavit of provenance carrying message digest values, distributed so copies sit outside the custodian's control, establishes a benchmark without requiring any platform at all.

How I work

Build incrementally. Test the failure path, not only the expected one. Document what went wrong. Keep a person in control of anything that matters.

Scope and limits

This is a journal, not a product. Nothing here is a security claim, a compliance certification, or a finished system. Where I do not know something, I say so.

Contact

Open to collaboration on records integrity research, and to practitioners willing to be interviewed.
