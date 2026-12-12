---
layout: project
title: "Engineering Ethics: The Boeing 737 MAX Crisis"
description: "An ethical analysis of the Boeing 737 MAX using the Luegenbiehl framework."
technologies: [Engineering Ethics, Public Safety]
image: /assets/images/boeing-737-max.jpg
---

**Author:** Mia Paz  
**NetID:** mkp86

## Background

Boeing developed the 737 MAX in response to growing competition from Airbus and the demand for more fuel-efficient aircraft. The introduction of larger engines changed the aerodynamic characteristics of the aircraft, leading Boeing to develop the Maneuvering Characteristics Augmentation System (MCAS) to improve its handling.

The original MCAS design relied on input from a single angle-of-attack (AOA) sensor at a time, making it vulnerable to incorrect sensor readings. In 2018 and 2019, Lion Air Flight 610 and Ethiopian Airlines Flight 302 crashed, resulting in a combined 346 deaths [1, 2]. While MCAS contributed to both accidents, there were also issues with how the aircraft was designed, tested, and approved. What makes this case particularly interesting from an engineering ethics perspective is how decisions outside of the technical design process contributed to its failure.

## Ethical Issues and Supporting Evidence

Earlier in the semester, we learned how to categorize engineering problems as hard, soft, or messy. In the Boeing case, MCAS design and sensor reliability were hard problems, while corporate culture and communication between departments were soft problems. The conflict between passenger safety and company profits was a messy problem because different stakeholders had competing priorities.

Using the Luegenbiehl framework, I narrowed my analysis to three ethical questions:

1. Should Boeing management have delayed the 737 MAX release to address safety concerns despite financial pressure?
2. Was it ethical to rely on a single sensor for MCAS when a malfunction could endanger passengers?
3. Was it ethical for Boeing to participate in certifying its own aircraft despite potential conflicts of interest?

I chose these three questions because they cover decisions made at different levels of the company and throughout the development process.

The National Transportation Safety Board (NTSB) found that Boeing's simulator testing reproduced unintended stabilizer movement but did not include additional cockpit warnings associated with incorrect AOA readings. This meant that the testing did not fully capture the conditions pilots would experience during an actual malfunction [1, p. 5].

The congressional investigation also identified production pressures and conflicts of interest within the certification process [2, pp. 12–16]. These findings made me question whether meeting regulatory requirements was enough to consider the aircraft safe.

## Assumptions and Definitional Clarification

In my Week 9 worksheet, I examined how different stakeholders might interpret the same ethical terms.

| Term | Boeing's possible perspective | Victims' families' possible perspective | FAA's possible perspective |
| --- | --- | --- | --- |
| Safety | Meeting safety requirements | Protecting passengers' lives | Ensuring safe aircraft operation |
| Transparency | Providing legally required information | Fully disclosing safety risks | Receiving complete technical information |
| Responsibility | Following procedures and regulations | Accepting responsibility for preventable deaths | Enforcing safety requirements |
| Trust | Maintaining customer confidence | Feeling safe when flying | Relying on accurate manufacturer information |
| Accountability | Correcting identified problems | Holding decision-makers responsible | Investigating violations |

For my analysis, I consider safety to mean more than meeting minimum regulatory requirements. Similarly, accountability should involve preventing future failures rather than simply correcting past mistakes.

There are also several things we cannot know with complete certainty, such as which managers understood the full extent of MCAS risks and how much financial pressure influenced specific engineering decisions. While financial pressure was documented, I do not assume that every Boeing engineer knowingly compromised safety.

## Ethical Analysis

### Safety vs. Profit

ASME Canon 1 places public safety first, while Canon 4 addresses engineers' obligations to their employers and the need to avoid conflicts of interest [3].

I believe Boeing management should have delayed the release of the 737 MAX until its safety concerns were addressed. Although delaying production would have been expensive, the financial consequences would not justify exposing passengers to avoidable safety risks. In this situation, Canon 1 should take precedence over loyalty to the company.

### MCAS Design

Relying on a single AOA sensor without sufficient safeguards made it possible for an incorrect reading to trigger MCAS. Boeing should have conducted more thorough testing and considered additional safeguards before approving the design.

ASME Canons 1 and 2 are relevant here because engineers are responsible for protecting the public and working within their areas of competence.

This issue reminded me of our Week 2 activity, where I represented airline pilots. My group focused on flying the aircraft and protecting passengers, but much of our knowledge depended on the information provided in pilot training materials. This was an example of an expert box, where one stakeholder has limited knowledge of what another stakeholder is doing.

Boeing needed to consider not only whether MCAS worked as intended but also whether pilots could recognize and respond to a malfunction under realistic conditions.

### Regulatory Oversight

The FAA delegated certain certification responsibilities to authorized Boeing employees. This created a potential conflict of interest because employees were expected to evaluate safety independently while also working for the company developing the aircraft.

ASME Canons 1, 4, and 7 are relevant because they address public safety, conflicts of interest, and honest public communication [3].

I do not think delegation is necessarily unethical, but there should have been stronger independent oversight of safety-critical systems like MCAS. Engineers should also have been able to communicate safety concerns to regulators without pressure from their employer.

## Practical Constraints and Solutions

### Step 9: Identifying Practical Constraints

It is easy to say that engineers should have spoken up, especially knowing what happened afterward. However, individual engineers may not have had the information or authority needed to change company decisions.

Engineers may have faced pressure to meet deadlines, reduce costs, or follow management expectations. Speaking out could have threatened their job security. Additionally, engineers working on separate subsystems may not have understood the full risks of MCAS.

These constraints could explain why some engineers were unable to take the ideal ethical action and may reduce their individual responsibility. However, they do not remove Boeing's responsibility to protect the public.

### Step 10: Avoiding Ethical Problems

To address these constraints, I would propose changes at three levels:

- **Individual:** Engineers should document safety concerns, communicate with other departments, and recognize when a problem needs to be brought to someone with greater authority.
- **Organizational:** Boeing should establish independent safety review teams with the authority to pause development or approval and protect employees who raise concerns.
- **Systemic:** The FAA should strengthen independent oversight of safety-critical systems and require testing that better represents realistic operating conditions.

Rather than expecting individual engineers to take on all the responsibility, companies and regulatory agencies should create an environment where engineers can raise concerns and have them properly addressed.

## Conclusion

After analyzing the Boeing 737 MAX crisis, I believe Boeing should have delayed the aircraft's release, implemented stronger safeguards for MCAS, and been subject to greater independent regulatory oversight.

One of my biggest takeaways from this case is that a technical problem can become much more serious when combined with poor communication and conflicting priorities. Even if an engineer completes their individual responsibilities, they may overlook how their work affects the larger system.

As a mechanical engineering student, I want to carry this lesson into my future projects by questioning assumptions, communicating with people outside my area of expertise, and considering who may be affected by my design decisions. Meeting project requirements is important, but it should not come at the expense of public safety.

---

## References

[1] National Transportation Safety Board. (2019). *Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance.* Safety Recommendation Report ASR-19-01. [View Report](https://www.ntsb.gov/investigations/AccidentReports/Reports/ASR1901.pdf)

[2] U.S. House Committee on Transportation and Infrastructure. (2020). *The Design, Development & Certification of the Boeing 737 MAX: Final Committee Report.* [View Report](https://www.govinfo.gov/content/pkg/GOVPUB-Y4_T68_2-PURL-gpo144993/pdf/GOVPUB-Y4_T68_2-PURL-gpo144993.pdf)

[3] American Society of Mechanical Engineers. (2024). *Code of Ethics of Engineers.* Society Policy P-15.7. [View Code of Ethics](https://www.asme.org/getmedia/1d9d64bf-f6a7-4e75-a8f5-0cabd8c04269/p-15-7-ethics_2.pdf)

[4] Cornell University, Mechanical and Aerospace Engineering. (2026). Course activity worksheets, Weeks 1–4 and 7–9.

[5] Cornell University, Mechanical and Aerospace Engineering. (2026). *Sample Responses for Luegenbiehl Framework Steps 9 and 10.* Course material.
