---
layout: essay
title: "Should the Engineer Sign? Ethics and the Boeing 737 MAX"
description: Using the Luegenbiehl framework to answer three "should" questions about MCAS, delegated certification, and pilot training on the Boeing 737 MAX
technologies: [Engineering Ethics, ASME Code of Ethics, Luegenbiehl Framework]
image: https://commons.wikimedia.org/wiki/Special:FilePath/Boeing_737_MAX_grounded_at_KMWH.jpg?width=1200
imagealt: Rows of grounded Boeing 737 MAX aircraft parked at Grant County International Airport, Moses Lake, Washington, in October 2019
byline: Steven Chen · Cornell University, Mechanical Engineering · Fall 2026
---

<div style="clear: both;"></div>

## Background

Boeing launched the 737 MAX in 2011 to compete with the Airbus A320neo. To save time and cost, Boeing kept the old 737 airframe and added larger, more fuel-efficient engines. Because the 737 sits low to the ground, the engines had to be mounted farther forward and higher, which made the nose tend to pitch up at high angles of attack (AOA). Boeing added the Maneuvering Characteristics Augmentation System (MCAS), software that automatically trims the horizontal stabilizer nose-down when it senses a high AOA. MCAS made the MAX handle like the older 737 NG, so pilots could switch planes without simulator training, which was a major selling point [1], [2].

In October 2018 and March 2019, Lion Air 610 and Ethiopian 302 crashed after a single faulty AOA sensor triggered MCAS over and over. In total, 346 people died, and the MAX was grounded for about 20 months [3], [5]. None of the people involved set out to build an unsafe plane, so this essay asks a narrower question: at each point where an engineer had to sign off, what should they have done?

## Ethical Issues

I started with ten "should" questions about the case. They ranged from whether a flight-control system should rely on one sensor to whether a Boeing employee working for the FAA should certify Boeing's own plane. I narrowed these to three because they are upstream: each one affected the design, the testing, the certification, and the training all at once.

1. **Safety assessment.** Before approval, when Boeing rated an MCAS failure as "Major," what testing or escalation should engineers have required on the single-sensor design and repeated activation?
2. **Delegated compliance.** How should a Boeing employee acting on the FAA's behalf balance duties to the FAA, to Boeing, and to the public?
3. **Pilot information.** Before the MAX entered service, what should pilots have been told and trained on about MCAS?

The people judged here are Boeing's safety and certification engineers, the Boeing employees who approved work for the FAA, and the FAA staff who signed off. I judge them by what they knew or could have found out before 2017, and I leave out the post-crash response.

## Evidence and Assumptions

The facts point to a chain of decisions rather than a single mistake. MCAS used only one of the plane's two AOA sensors [1]. In 2016, a design revision raised MCAS's authority from about 0.55 to 2.5 degrees of stabilizer movement per activation, and MCAS could fire again after every pilot trim input. The Lion Air crew fought it more than 20 times [1], [2]. An alert that warns pilots when the two AOA sensors disagree did not work on about 80% of the fleet [2]. Boeing's safety analysis assumed pilots would respond to an MCAS failure within about four seconds, but in a 2012 simulator test a Boeing test pilot took more than ten seconds and called the result "catastrophic" [2].

The organization made these risks harder to catch. The FAA delegated more and more of the certification work to Boeing's own employees, from 32% of the detailed certification plans in 2013 to 87% by 2016, with fewer than 50 FAA staff overseeing about 1,500 Boeing designees [1]. FAA engineers were never directly told about the 2.5-degree change, and MCAS was removed from the pilot manual through a verbal approval that was never documented [1]. In Boeing's own 2016 survey, almost 40% of these designees reported feeling undue pressure [1].

Some facts are missing. The reports don't say who chose the single-sensor design or why the 2.5-degree change wasn't reported. I assume both followed from the failure being rated "Major" instead of "Catastrophic," since a Major rating does not require a backup, and from Boeing treating the change as a routine update. I also can't show that pressure was applied to any specific MCAS decision, so I treat pressure as part of the environment rather than blaming individuals.

Value-laden terms also matter. To Boeing and the FAA, "safe" meant meeting certification requirements, and by that standard the MAX was safe when it was approved [1]. To the victims' families, "safe" means a passenger can board without doubt, and "acceptable risk" doesn't exist if the risk could have been removed and cost was the reason it wasn't. In this essay, I define safety as something shown by testing under realistic conditions, not just by paperwork, and acceptable risk as risk that remains only after the key assumptions have been checked.

## Ethical Analysis

Four ASME canons apply most directly [4]. Canon 1 says to hold the public's safety paramount. Canon 2 says to work only within one's competence. Canon 4 says to act as a faithful agent for the employer and avoid conflicts of interest. Canon 7 says to make only objective and truthful statements. The main conflict in all three issues is between Canon 1 and Canon 4. In life-critical systems I think Canon 1 always comes first, and competence under Canon 2 is how an engineer meets it.

For the safety assessment, the engineers should have re-run the hazard analysis after the 2.5-degree change, because a system with four times the authority is not the system that was first approved. They should have tested repeated activation instead of assuming it was "no worse than" a single one, and tested whether real pilots could respond in four seconds. If they couldn't show it, they should have escalated, which would have forced a second sensor. The fix Boeing made after the crashes, comparing both sensors and letting MCAS activate only once, shows this was technically easy [5].

For delegated compliance, a Boeing employee acting for the FAA should rank public safety first, honesty to the FAA second, and loyalty to Boeing third. In practice, that means telling FAA engineers about the 2.5-degree change, refusing descriptions that hide what changed, documenting approvals, and reporting pressure.

For pilot information, MCAS should have been described in the manual, and simulator training should have been required unless pilot response had actually been tested. Boeing's goal of no simulator training should have been a result of the safety analysis, not a requirement placed on it.

## Constraints and Solutions

In reality, engineers faced constraints that made the ideal action hard. Schedule pressure from Airbus and a sales promise of no simulator training made safety requests look like business failures. Boeing had agreed to discount each plane by at least $1 million for its largest MAX customer if simulator training was required [2]. Boeing's hierarchical culture and the survey results suggest speaking up could feel like a career risk. Information was split between teams, so no one saw the full picture. The four-second assumption and the rules for derivative aircraft followed FAA guidance, so engineers could believe meeting the standard was enough. Designees were also paid by the company they were reviewing.

I think these constraints reduce individual blame but don't remove it. The harm was catastrophic, and the right action, like asking for a test or telling the FAA, was cheap.

Prevention should target the constraints themselves. Individually, engineers need ethics training on employer loyalty versus public safety and should log every safety assumption along with whether it was tested. Organizationally, Boeing needs an independent safety board that can stop certification, an automatic re-review whenever a safety input changes, and separation between designing a part and approving it. Systemically, the FAA should keep control of new or safety-critical systems. Congress's 2020 Aircraft Certification, Safety, and Accountability Act moved in this direction by requiring disclosure of safety-critical information and increasing penalties for pressuring designees [6].

## Conclusion

The 737 MAX shows that a disaster doesn't need a bad person. Each link in the chain was defensible on its own, and the plane was certified as compliant. The failure was in the gaps: between compliance and real safety, between what one team knew and another didn't, and between what the analysis assumed and what anyone had tested. The Luegenbiehl framework is useful because it makes you state your assumptions, define your terms, and decide whose interests come first before the pressure to sign. My answer to all three "should" questions is the same. When an assumption that public safety depends on can't be tested, the engineer should say so on the record and not sign until it is.

## References

[1] U.S. Department of Transportation, Office of Inspector General, *Weaknesses in FAA's Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8*, Report No. AV2021020, February 23, 2021.  
[2] U.S. House Committee on Transportation and Infrastructure, *Final Committee Report: The Design, Development & Certification of the Boeing 737 MAX*, September 2020.  
[3] National Transportation Safety Board, *Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance*, ASR-19-01, September 19, 2019.  
[4] ASME, *Code of Ethics of Engineers*, Society Policy P-15.7.  
[5] Federal Aviation Administration, *Summary of the FAA's Review of the Boeing 737 MAX: Return to Service of the Boeing 737 MAX Aircraft*, November 18, 2020.  
[6] Aircraft Certification, Safety, and Accountability Act, Division V of the Consolidated Appropriations Act, 2021, Pub. L. 116-260, December 27, 2020.

*Photo: Grounded 737 MAX aircraft at Grant County International Airport, Moses Lake, WA, October 2019. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Boeing_737_MAX_grounded_at_KMWH.jpg), CC BY-SA.*
