---
layout: single
title: Master’s · Year 2 & After
short_title: S2 Year 2 + Post-S2
subtitle: Finishing When I Had Already Mentally Left
period: 2025–2026
chapter: 9
personal_series: college-life
story_slug: 09-masters-year-2
permalink: /personal/09-masters-year-2/
story_status: published-v4.0.3
previous_chapter: 08-masters-year-1
next_chapter: 10-epilogue
author_profile: true
lang: en
translation_url: /id/personal/09-masters-year-2/
hidden: true
sitemap: false
search: false
tags:
- story-of-college-life
- academic-journey
- masters
- thesis
- ecg
- numerical-methods
- deep-learning
- mathematics
- data-science
- software-engineering
- publication
- teaching-assistant
- independence
- personal-growth
robots: noindex, nofollow, noarchive
---
<p class="odm-kicker">Story of College Life · Chapter 9 of 10</p>

## Finishing When I Had Already Mentally Left

<p class="odm-lead">The second master's year produced some of my strongest research outcomes and some of my weakest motivation as a student. Both are true at the same time. I could still teach, help with research, work at conferences, and eventually win a Best Paper award—while repeatedly not wanting to open the thesis that was supposed to finish the degree.</p>

## “What else am I looking for here?”

The demotivation did not arrive as one dramatic collapse.

It grew slowly.

Then it stopped being subtle.

By early 2025, I increasingly felt:

> *What else am I actually trying to find at Tel-U as a student?*

That question was dangerous because I still had work left.

I could probably have finished the degree in **three semesters**.

I did not.

The fourth semester became necessary because Thesis 2 was not completed when I first took it.

That was not because I lacked the technical ability to finish.

Ability and motivation are different variables.

Unfortunately, universities do not let you graduate from the ability variable. 😭

## The months where everything moved slower

From roughly February to September 2025, demotivation became heavy.

Thesis work slowed.

Research editing slowed.

Assistantship quality and speed started slipping compared with my own earlier standard.

I could still perform.

I could still cover responsibilities.

But the version of me who once attacked academic tasks with enthusiasm was less reliable.

The international-class students helped.

Teaching could still give me bursts of energy.

Research supervision-like work could still feel meaningful.

My own thesis?

Different story.

Code failed.

Experiments changed.

I was dissatisfied.

Methods did not behave like the papers had made them look.

So I kept changing things.

Trying combinations.

Discarding them.

Trying again.

Technical uncertainty and personal demotivation became excellent roommates.

Chaos, basically. 😭

## Semester 3

The coursework did not disappear:

| Course | Grade |
|---|:---:|
| Advanced Data Mining | A |
| Digital Business | A |
| Advanced Natural Language Processing | A |
| Thesis 2 | *not completed; repeated next semester* |

### Advanced Data Mining

I genuinely liked this course.

One thing that stayed with me was a question about educational data.

For a project, I felt that education datasets would be much more meaningful if they represented actual learning behavior—something closer to LMS logs, interaction traces, progression, or other process data—rather than merely treating “education” as a convenient label on a static dataset.

That thought would matter later when education became more explicit in my future research planning.

### Digital Business: software sends another message

This course became unexpectedly important.

We discussed how research and technology move through levels of readiness and commercialization—ideas such as **TRL** and **Katsinov**.

And suddenly a familiar question returned:

> **What happens after the model works?**

A data-science model can be a research result.

But if the goal is impact, it can become:

- software;
- a platform;
- a service;
- a product;
- perhaps eventually a business.

This was one of the moments when software engineering stopped looking like an old D3 identity I had escaped.

It started looking like the engineering layer needed to move research toward use.

My reaction was basically:

> *Oh no. We're doing software again.*

Software:

> *Always have been.* 😭

And for the first time, I was more amused than angry.

I could even imagine entrepreneurship around academic life someday—software, educational services, or something completely different that still serves people who study and work around universities.

No detailed business empire yet.

Calm down, Professor Shark Tank. 😭

### Advanced NLP

I was interested.

Also not completely obsessed.

Conference work caused me to miss an assignment around the middle of the semester.

I submitted it late.

Still finished with A.

Earlier Wandi might have treated that as proof that everything was fine.

Older Wandi had a different reaction:

> *Do not make lateness part of the identity just because you got away with it.*

### Thesis 2

This is the important one.

I took it.

I did not finish it.

So I had to repeat it.

No sophisticated metaphor required.

The thesis simply was not done.

## The methodology stops obeying the proposal

The proposal had looked neat.

Implementation did not care.

The initial Rational Bézier-Bernstein and Abel's Bernstein directions were tested, but my implementations behaved differently from the reference papers.

The more I tried to force the proposal to remain unchanged, the less convincing it felt.

So the method evolved.

That evolution came from several directions:

- my own implementation experiments;
- PHN's feedback;
- reviewer questions;
- publication needs;
- and the simple fact that some approaches were not working the way I needed them to.

By September 2025, the methodology underwent a major revision.

The final thesis became a different and stronger research problem:

> **how to combine class balancing, physiologically meaningful ECG reconstruction, numerical interpolation, and deep learning for arrhythmia classification.**

## Why TVD-MM also left the center

The proposal had used TVD-MM denoising and bottom-up segmentation.

Later, I shifted toward **NeuroKit2's ECG processing tools**.[^neurokit]

One practical reason was that NeuroKit provided a more complete ECG-oriented workflow, including tools useful for locating physiological components such as P-, QRS-, and T-wave structures.

That aligned better with the final segment-wise interpolation design.

Again:

> **changing the method was not betraying the proposal.**

It was what happened after the proposal met implementation.

## The final research finally looks like the thesis

The final framework was much more integrated.

The thesis title itself had expanded with the methodology:

> **Numerical Methods Approach for Electrocardiogram Waveform Interpolation and Arrhythmia Classification**

The same ECG research line was also connected to a **2025 national DRTPM-funded PPS–PTM master's-thesis project**, *Development of a Numerical Model for Approximating Arrhythmic ECG Waveforms*, where I served as a **Student Research Member**.

The final study used only the **MIT-BIH Arrhythmia Database** from PhysioNet and organized **24,897 segmented beats** from 10 out of 48 records into AAMI classes.[^mitbih]

I used a stratified **80:20 training-test split**.

The data was heavily imbalanced, especially for minority arrhythmia classes.

So **SMOTE** entered the pipeline—but only on the training side.

The test set remained based on original ECG beats rather than synthetic samples.

I wanted the model evaluated on data it had not manufactured for itself. 😭

But SMOTE created a new problem:

synthetic balancing can improve class counts without guaranteeing that the resulting ECG morphology looks physiologically convincing.

That gave numerical interpolation a new job.

Not simply:

> *approximate ECG because interpolation is mathematically interesting.*

But:

> **refine synthetic ECG morphology so the classifier learns from a better representation.**

The final study compared:

- Bernstein interpolation;
- Bézier-Bernstein interpolation;
- Lagrange-Chebyshev interpolation;

with:

- CNN;
- CNN-LSTM;
- CNN-BiLSTM;

across **15 experimental scenarios** involving raw, SMOTE-balanced, and interpolation-refined training variants.

By then I had learned not to let the experiment grade its own homework. 😭

## The proposal predicted one thing. The thesis found another.

This part still makes me smile.

The early proposal expected Bernstein-family approaches to outperform Lagrange-Chebyshev.

The final thesis found the opposite.

**Lagrange-Chebyshev became the strongest interpolation method.**

And the best overall classification framework combined:

> **SMOTE + Lagrange-Chebyshev + CNN-BiLSTM**

with a macro F1 of about **0.9580**, macro specificity of **0.9928**, balanced accuracy of **0.9563**, and MCC and Cohen's kappa both around **0.9614**.

The improvement was not judged only by accuracy.

We also used broader metrics and statistical validation, including McNemar's test and paired bootstrap resampling.

S1 Wandi had been told:

> *Stop staring only at accuracy.*

S2 Wandi responded:

> *Fine. Here are more metrics than anyone asked for.*

Character development.

The more serious lesson was:

> **My hypothesis being wrong did not mean the research failed. It meant the research had enough evidence to disagree with me.**

That is what research is supposed to do.

## Bali again, and then again

Academic work outside the thesis continued.

By this stage Bali had become almost a recurring workplace:

- mangrove data collection;
- conference editing;
- parallel-session hosting;
- presenting;
- supporting visiting researchers;
- and helping with research logistics.

In August 2025 I returned for mangrove fieldwork.

In November I returned for ICDSG.

By the end of S2, there had been six academic visits to Bali since the first fieldwork trip in 2023.

The joke was that I had started by visiting PHN's home island for research and somehow kept getting academic sequels.

The more serious point was that I was learning what long-term collaboration looks like.

Repeated work.

Repeated trust.

And, in my case, eventually too much comfort inside that trust.

## ICDSG: good output, messy process

The **1st International Conference on Data Science and Geoinformatics (ICDSG 2025)** took place in Bali on **November 26–28, 2025**.[^icdsg]

I was in Bali from roughly November 23–30.

My roles included editing, parallel-session work, presenting, and liaison support.

I had been slow editing papers.

My thesis still was not finished.

My motivation was not exactly in championship form.

The conference paper was titled:

> **Lagrange–Chebyshev Interpolated CNN–LSTM Framework for ECG Arrhythmia Classification**[^icdsg-paper]

Then it received a **Best Paper Award**.

I did not expect it.

At all.

One continuity detail matters here because the conference paper and the final thesis were related but **not identical**.

The ICDSG paper centered on a **CNN–LSTM** framework.

The final thesis later compared CNN, CNN-LSTM, and CNN-BiLSTM more broadly and found **CNN-BiLSTM** strongest in the best overall configuration.

I do not want the memoir to quietly merge two different research outputs just because they belong to the same research line.

That award became one of the clearest S2 contradictions:

> **some of my strongest external research outcomes happened while my internal motivation was a mess.**

A CV can look healthy while the person writing it is tired.

## Teaching still survived longer than motivation

Assistantship motivation had declined, but teaching still retained more energy than thesis work.

William and Manu increasingly took larger roles.

That was useful academically.

It also became necessary personally.

I had been an assistant for around four years.

I had spent roughly three and a half years under PHN's supervision across thesis and academic work.

I started asking:

> *If I keep holding the assistant role because I am comfortable here, when exactly do I become independent?*

William and Manu becoming the next generation of assistants made the answer easier.

I could step back without abandoning the students.

That was healthier for everyone.

## When PHN stopped giving me more work

The dependency problem became impossible to ignore near the end.

PHN told me to focus on finishing the thesis.

For my own good, he temporarily stopped involving me in some of his research activities.

I missed an ICICyTA trip to Yogyakarta.

Some teaching responsibilities were handed to William and Manu.

Objectively?

Reasonable.

Emotionally?

I fell apart more than I should have.

I became down enough to cry.

And that reaction exposed something embarrassing:

> **I had become too emotionally attached to being useful inside PHN's academic ecosystem.**

But dependence was only part of it.

The more accurate explanation was a **combination of four things**:

- blurred boundaries;
- familiarity;
- dependency;
- and ego.

None of them, by itself, meant I had stopped being professional.

I could still teach.

I could still support students.

I could still finish academic work.

The problem was that, together, those four factors were affecting **how consistently and efficiently I performed** inside a relationship that had accumulated a lot of trust, history, and emotional weight.

Years of hearing “Bro,” working together, traveling for research, teaching around the same courses, and being trusted with repeated responsibilities had made the relationship feel unusually familiar to me.

Somewhere in my head, PHN had become a little more ***abang*-like** than simply *lecturer/supervisor*.

I still respected him academically.

But I sometimes behaved with the looseness of someone who assumed the relationship itself would protect me from the consequences of being late, slow, careless, or overly casual.

That was not a fair assumption.

The important correction is this:

> **PHN's warmth did not erase the professional relationship.**

He did not owe me endless tolerance because he trusted me.

Calling me “Bro” was not permission to stop thinking about consequences.

If my work affected his time, workload, trust, students, collaborators, or deadlines, then my behavior had consequences whether the relationship felt formal or familiar.

And professionalism is not something a person either possesses or loses in one dramatic moment. It can remain present while lateness, slowness, poor judgment, or emotional dependence quietly make performance worse.

There was another lesson hidden inside all of this.

By then I had become more comfortable being the target of a joke.

That was very different from allowing people to treat me badly.

In a healthy relationship, teasing has timing, context, and mutual understanding. Sometimes I could be the punchline. Sometimes someone else could. The important part was knowing when everyone was still laughing together.

> **Being able to laugh at myself is useful. Being available for humiliation is not.**

That distinction mattered because my younger self had often swung between two bad extremes: taking things too personally, or tolerating too much because I wanted to preserve the relationship.

Neither was the goal.

That was my boundary to manage.

So when the responsible decision became:

> *No more side quests. Finish your own thesis.*

part of me experienced it almost like rejection.

It was not rejection.

It was supervision.

And, in hindsight, it was also a **boundary reset**.

I eventually talked openly with PHN about my mistakes during assistantship, my ego, my dependence, the way I had become too comfortable, and the fact that comfort had sometimes made me less careful than I should have been.

He had also reminded me that assistantship was not merely an informal favor exchanged between familiar people. **It was work, with responsibilities attached to a contract.** Familiarity could make the environment warmer; it could not make those responsibilities optional.

That warning reached beyond S2.

A future doctoral or research supervisor might appreciate my ability, curiosity, or technical skill, but none of those would compensate forever for repeated carelessness. In a new environment, there might be no long history of trust to cushion bad habits.

Sometimes a supervisor does not need a dramatic confrontation.

They can simply decide that the working relationship is no longer worth continuing.

**Wassalam. 😭**

Funny word.

Very unfunny professional outcome. ⚠️

Internal conflict, season two.

Same main character.

Better self-awareness. 😭

## Ego version four

The ego was not gone.

It had simply learned postgraduate vocabulary.

Sometimes I could be reflective.

Sometimes I could still behave like the most academically experienced toddler in the building.

That is an exaggeration.

Mostly. 😭

But the shape of the ego had changed.

During D3, it often sounded like:

> *The problem is outside me. I know better.*

During the strongest S1 periods, it could sound like:

> *My grades prove that I belong above the path I came from.*

Late in S2, it could sound much quieter:

> *I am experienced. I am trusted. I am close to the people here. Things will probably be fine.*

That version was dangerous because it could turn familiarity into entitlement.

> **Entitlement can wear the clothes of familiarity.**

Being trusted did not mean I could be careless.

Being close to a mentor did not mean consequences disappeared.

Being useful in many projects did not mean my own unfinished responsibilities became less important.

The difference from D3 was important, though.

During D3, I often believed the problem was mostly outside me.

During late S2, even when emotions were strong, I could increasingly recognize:

> **I am contributing to this problem.**

That did not make the conflict comfortable.

It made it useful.

## Semester 4

The final semester looked much smaller on paper:

| Course | Grade |
|---|:---:|
| Thesis 2 | A |
| Advanced Data Visualization | AB |

### Advanced Data Visualization

AB was fair.

I believed I might have been capable of A.

I had also submitted something late because of conference work.

And by then I was actively trying not to turn grades into something I could negotiate emotionally.

If the work quality was AB, take the AB.

Growing older should mean becoming more capable of accepting an outcome without searching for an exploit.

### Thesis 2, again

Second attempt.

This one had to finish.

## December 23 to January 13

Near the end, PHN made the priority extremely clear:

> **finish the thesis first.**

So many other activities were stripped away.

No extra research.

Less teaching.

Fewer side responsibilities.

The thing I had avoided now had nowhere left to hide.

And still, motivation was terrible.

In the final weeks before the defense, there were days when I genuinely did not want to touch the thesis.

But by then the work was no longer only about what I felt like doing.

There were responsibilities to:

- myself;
- PHN;
- my parents;
- the academic process;
- and the people who had already invested time in helping me finish.

Three or four days before the defense, I even moved myself into a hotel/dormitory environment near campus because I could not concentrate properly at home.

That detail says more about the state I was in than any motivational quote could.

I did not suddenly become inspired.

I changed the environment and forced the work forward.

Sometimes discipline is not beautiful.

Sometimes it is just:

> **do the next necessary thing while your motivation is offline.**

## The final monitoring was not flattering

Before the defense, the feedback was blunt.

My understanding was judged as not always coming through clearly in presentation.

Some answers were inefficient.

Some went beyond the question.

Some did not hit the point directly enough.

There were still weaknesses in explaining hypotheses and objectives.

My own assessment of that stage was harsh.

I was already emotionally prepared for a final result around AB or B.

Maybe worse, if the defense went badly.

For once, I truly did not care much about preserving a perfect-looking grade.

I wanted the degree finished.

That was the state in which I entered the defense.

## January 13, 2026

The defense happened.

I presented.

Answered.

Finished.

Then took photos with PHN, the examiners, colleagues, and other people around the moment.

Messages arrived.

Congratulations came through WhatsApp and Instagram.

I still did not know the grade.

Then I saw PHN congratulate me publicly:

> **A.**

My reaction was basically:

> *Wait, what?*

I had already surrendered the expectation.

B?

Fine.

Even a lower passing grade?

At that emotional stage, I just wanted S2 to end.

Instead, the formal evaluation gave me A.

I was grateful.

But I do not want the memoir to turn that into:

> *See? I was secretly amazing all along.*

No.

The better sentence remains:

> **The final grade was far better than how I personally evaluated my own performance.**

Both assessments can exist.

The examiners assessed the completed thesis and defense formally.

I assessed the gap between my performance and the standard I wanted for myself.

## A grade and a feeling can tell different stories

The A mattered.

It was not fake.

I am not going to reject an assessment just to perform humility.

But the discomfort also mattered.

Because the defense exposed:

- preparation problems;
- communication problems;
- fatigue;
- overlong answers;
- dependence;
- blurred boundaries;
- and the consequences of allowing motivation to collapse for too long.

The grade records achievement.

The discomfort records growth.

I need both.

## January 30, 2026: academically complete

The defense on January 13 was the major academic event.

It was not the same thing as the degree being formally complete.

After the final revision process, my S2 academic completion was confirmed on **January 30, 2026**.

I finished the **55-credit Master (S2) record** with a GPA of approximately **3.75 / 4.00** and **High Distinction**.

Seventeen days separated the defense from formal completion.

The graduation ceremony was still almost three months away.

That distinction between **defense**, **academic completion**, and **graduation** had become familiar by then.

Apparently every degree in this memoir needed at least three different endings. 😭

## Software Engineering returns through the front door

Digital Business had already reopened the question.

The defense and thesis recommendations pushed it further.

A reviewer can look at a mathematically grounded data-science model and ask:

> **Okay. What system are you actually going to build?**

What tools?

What hardware?

Can it run in real time?

How would it reach wearable monitoring?

What about computational complexity?

Those are not purely data-science questions.

They are engineering questions.

And suddenly the D3 skillset looked very different.

Programming.

Architecture.

Deployment.

Testing.

Integration.

Interfaces.

Systems.

The things I had once treated as evidence that I was far away from mathematics were now exactly what could turn mathematical data science into something usable.

The journey had become:

> **Mathematics**  
> → **Software Engineering using a little mathematics**  
> → **Data Science using much more mathematics while trying to isolate Software Engineering**  
> → **integration**

A lot of people move from data science toward software engineering or AI engineering because the model eventually needs to live somewhere.

I had somehow taken the scenic route:

> software first → data science → deeper mathematics → back to software as integration.

Very efficient career planning. No notes. 😭

## The ten had all graduated

Around this broader period, another personal timeline quietly closed.

The ten friends who had become my strongest D3–S1 reference points had never moved through college on one synchronized schedule.

That was part of the lesson.

Some had finished before my own S1 completion.

**Riza** and **Rara** had already moved into post-S1 life, and **Alan** completed S1 about one semester before me.

IFX cohorts like **Azmi**, **Andiez**, **Huda** already have a job with more sustain position.

After I completed S1 in August 2023, **Akhdan** followed about one semester later.

**Ilham** and **Afina** completed their S1 journeys about two semesters after mine.

**Dhio** followed roughly four semesters after my S1 completion.

The others crossed their own finish lines across that wider period too.

By the time Dhio finished, **all ten had graduated from S1**.

Ilham's graduation felt especially warm because the old ***Abang*** dynamic had continued beyond the D3 final-project questions.

I had still been able to help him along the way.

The degree was his achievement—his work, his persistence, his decisions—but I was grateful that I could remain one small part of the support around his journey.

With Afina, I marked the milestone with a **small token of gratitude**: not a ranking, not an award for human worth, just a sash, photo, and a personal thank-you for having been part of a period that expanded my standards and academic world.

And with all ten, in whatever form fit the relationship, I was happy to say congratulations and hope that whatever came next would be good for them.

By then, the list no longer felt like ten students moving through one college story.

It felt like ten people moving into different adult futures.

College friendships, I had learned, have **eras**.

Football does too. There are older generations people still call legendary. Then there were years when **Cristiano Ronaldo and Lionel Messi** seemed to occupy the center of almost every conversation about the sport. Eventually even that era changed, and newer generations took more of the spotlight.

The change did not make the previous era less real.

People can work the same way.

Some stay close.

Some change roles.

Some become occasional messages or graduation congratulations.

Some mostly belong to one extraordinary period of your life.

And some eras become legendary partly because they eventually end.

Apparently college life also has a transfer window. ⚽😭

> **The point was never who crossed first. The point was that each of them had changed something in how I learned to cross my own path.**

## April 25, 2026: graduation

My **graduation ceremony** came on **April 25, 2026**. Tel-U scheduled Faculty of Informatics graduates in the second session that day at TUCH.[^graduation-2026]

Tel-U had now been the setting for three higher-education graduations in my life:

- D3;
- S1;
- S2.

I had been born in Bandung.

I lived close enough to campus that the commute could be almost absurdly short.

And I had spent most of my adult academic formation in the same institutional ecosystem.

At some point I joked about being a “big fish in a small pond.”

But that metaphor can feed exactly the ego I was trying to manage.

A better version is:

> **I had become a fish that knew this pond too well.**

Not necessarily too big.

Too familiar.

For work?

I could still commit seriously to Tel-U if the role made sense.

For another degree?

**My preference was different.**

I wanted a new academic environment, new perspectives, different supervision, and a chance to learn without relying so heavily on the familiarity I had accumulated over eight years.

But I no longer wanted to turn a preference into another rigid identity.

If circumstances changed and what I believed to be Allah's best plan eventually brought me back to Tel-U for S3, I would not automatically treat that as a failure to grow.

The more important question would be:

> **Would I still be expanding the world I learn from?**

A different campus would be one way to do that.

It would not be the only way.

## Post-S2: stepping down without disappearing

Graduation did not mean I blocked PHN and escaped into the mountains. 😭

I still helped.

But the teaching-assistant structure was beginning to shift.

PHN increasingly **plotted William and Manu into the more active assistantship roles**.

That made sense.

**William was still an active S1 student in Semester 6**, while **Manu had entered Semester 1 of an S2 fast-track pathway**. They were still in the phase where assistantship could become a major part of their academic development, much as it once had for me.

Their involvement could therefore be more intensive.

Mine was becoming lighter.

And this time, I increasingly understood that as a transition rather than a loss.

I could help orient them.

Share context.

Answer questions.

Point out mistakes I had already paid tuition for emotionally. 😭

Then let them carry more of the role themselves.

PHN still gave me **occasional teaching-assistant or academic tasks after S2**, but not nearly as many as when I was an active student.

That difference was healthy.

What changed after S2 was **not** that professionalism suddenly appeared. I had already been capable of working professionally before graduation.

Teaching also stopped being as high a priority for me as it had been during the most active assistantship years.

That did not mean I stopped valuing teaching.

It meant I no longer needed assistantship to occupy such a large part of my academic identity.

At the same time, my involvement in **proposal and final-project guidance** continued.

The difference was freedom.

I could still discuss methods, review drafts, help students structure a proposal, or act as an informal second pair of eyes—but with much less of the feeling that every request had to become part of my daily structure.

In other words, I was learning to **release assistantship consciously while keeping mentorship and academic support in a healthier form**.

What changed was the **weight around the work**.

There were fewer overlapping tasks.

Fewer expectations competing with the thesis.

Less pressure to remain constantly available.

And much less emotional significance attached to whether I was being given the next task.

That made the work feel noticeably less burdensome.

William could take a larger role in Advanced Calculus assistance, so does Manu in another course.

I could guide rather than occupy the center.

If students needed occasional help, I could help.

If PHN or colleagues needed something within my capacity, I could contribute.

But contribution no longer needed to mean permanent availability.

And being asked to help no longer needed to function as proof that I still belonged in academia.

The post-S2 relationship was beginning to look more like what I wanted all along:

> **continued collaboration with more space, clearer ownership, and fewer reasons to confuse being needed with being secure.**

I could contribute because the work made sense and I had capacity—not because I needed continuous involvement to reassure myself that I still belonged.

Four years was enough experience to learn from the assistant role.

Eventually an assistant has to become something else.

## Another degree, another publication debt

And yes:

research still had unfinished publication work.

Again.

This was starting to become a pattern.

The first memorable version had happened before S2, when my S1 autism work continued beyond graduation and eventually became the JCSE paper.

Now S2 was doing the same joke in a different costume.

Conference done.

Degree done.

Journal extension still waiting.

At this point the joke had become institutional tradition. 🧾

> **Graduate first. Reviewer comments later.** 😭

The exact post-S2 journal extension was still part of the work-in-progress pipeline when I wrote this chapter, so I am deliberately not pretending an unfinished paper already has a finished ending.

That is the annoying thing about publication debt.

Unlike tuition debt, it sometimes survives graduation with excellent continuity. 😭

The difference was that I understood the pattern now.

Research projects can extend beyond degrees.

That is normal.

What I needed to change was not whether I continued collaborating.

It was **how much of my identity depended on being continuously pulled into someone else's next task.**

## What I thought then

> *I just want this degree finished. After that I can figure out what I actually want without another semester sitting on top of me.*

## What I think now

> *The crisis was not proof that I lacked ability or that academia was the wrong career. It was proof that familiarity, blurred boundaries, dependence, ego, and motivation had become entangled. I did not need to stop collaborating. I needed to stop outsourcing ownership—and stop treating professional warmth as protection from consequences.*

<div class="odm-reflection"><strong>Looking back:</strong> S2 Year 2 produced the clearest version of my research identity and the clearest evidence of my personal weaknesses at the same time. The ECG work became mathematically richer and technically stronger. Lagrange-Chebyshev, SMOTE, and deep learning eventually formed a coherent classification framework. A paper won Best Paper. The thesis received A. Yet I also procrastinated badly, repeated Thesis 2, moved slowly in work I normally handled faster, blurred the boundary between professional mentorship and abang-like familiarity, reacted emotionally when PHN removed side projects so I could focus, and entered the final defense with almost no concern left for the grade. Success did not cancel the unhealthy parts of the process. The unhealthy parts did not erase the success either.</div>

For the first time in years, there was no next Tel-U semester waiting for me.

No course list.

No obvious student role.

No safe reason to remain exactly where I was.

The next direction would have to be chosen deliberately.

[^mitbih]: G. B. Moody and R. G. Mark, **MIT-BIH Arrhythmia Database**, PhysioNet. The database contains 48 half-hour, two-channel ambulatory ECG excerpts from 47 subjects and is a long-standing benchmark for arrhythmia research. [PhysioNet](https://physionet.org/content/mitdb/1.0.0/).

[^neurokit]: **NeuroKit2** provides ECG cleaning, peak detection, and delineation tools, including identification of P-wave, QRS-complex, and T-wave structures. [NeuroKit2 ECG documentation](https://neuropsychology.github.io/NeuroKit/functions/ecg.html).

[^icdsg]: The official ICDSG 2025 site lists the conference at Aston Denpasar Hotel & Convention Center, Bali, on **November 26–28, 2025**. [ICDSG 2025](https://icdsg.org/2025/).

[^icdsg-paper]: W. Y. Kurniawan, P. H. Gunawan, N. Alias, N. Aquarini, and M. Ilyas, **“Lagrange–Chebyshev Interpolated CNN–LSTM Framework for ECG Arrhythmia Classification,”** *2025 1st International Conference on Data Science and Geoinformatics (ICDSG)*. DOI: [10.1109/ICDSG67714.2025.11381368](https://doi.org/10.1109/ICDSG67714.2025.11381368).

[^graduation-2026]: Telkom University, **Wisuda Periode II TA 2025/2026**. The official information lists April 24–25, 2026 for the graduation period and the Faculty of Informatics in Session 2 on April 25 at TUCH. [Official graduation information](https://jakarta.telkomuniversity.ac.id/wisuda/).

{% assign story_pages = site.pages | where: "lang", page.lang | where: "personal_series", "college-life" %}
{% if page.previous_chapter %}
  {% assign previous_item = story_pages | where: "story_slug", page.previous_chapter | first %}
{% endif %}
{% if page.next_chapter %}
  {% assign next_item = story_pages | where: "story_slug", page.next_chapter | first %}
{% endif %}

<div class="odm-chapter-nav">
  {% if previous_item %}
    <a href="{{ previous_item.url | relative_url }}">← Previous chapter</a>
  {% else %}
    <a href="{{ '/personal/' | relative_url }}">← Story index</a>
  {% endif %}

  {% if previous_item %}
    <a href="{{ '/personal/' | relative_url }}">Story index</a>
  {% endif %}

  {% if next_item %}
    <a href="{{ next_item.url | relative_url }}">Next chapter →</a>
  {% endif %}
</div>
