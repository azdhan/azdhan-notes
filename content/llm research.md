MEDIANAMA

**Technical Issues with SIM Binding**

**November 2026**

**MediaNama held an invite-only virtual roundtable, "Technical Issues with SIM Binding," on November 13, 2026, ahead of a compliance deadline set by the Department of Telecommunications (DoT), i.e., December 31, 2026.**

The discussion examined how a messaging platform could establish that the SIM card registered to an account is still in the phone, whether Android and iOS allow that check at all, and whether it would reduce the fraud it is meant to stop. It followed MediaNama's December 2025 discussion on the impact of the direction, which had asked whether the check could be built.

At the roundtable discussion, participants and speakers worked through what a check can establish at the app, operating-system and telecom-network layers, and where each of those layers runs out. They tested the mechanism against the devices and workflows people actually use, and against the frauds the direction names. They also set out what would work instead, and what the department has not answered.

**Our objective was to identify:**

* What a messaging app can actually learn about SIM state, and what it cannot.
* The difference between a one-time verification, a device binding and a continuing check that the linked SIM is present and active.
* Which layer performs the check: the app, the operating system or the telecom operator, and what each would need to supply.
* Whether repeated OTP, operator-assisted silent authentication and operating-system signals survive a change in SIM state or a loss of connectivity.
* How the mechanism handles eSIMs, dual-SIM handsets, tablets without a SIM, and existing devices that may need a software update.
* What happens to linked desktop sessions, QR-based relinking, cloud automation, enterprise APIs and AI agents on messaging platforms.
* The workflows that break for individuals: travel, remote work, emergency access, and messaging where the network does not reach.
* The business consequences for customer support, logistics, e-commerce updates, CRM integrations and small firms whose only customer number is one handset.
* How fraudsters would adapt, including through phishing, SIM swaps and the purchase of KYC'd SIMs.
* The evidence needed to justify the check: a threat model, a baseline and a measure of success.
* Who bears the cost of each verification, and whether the operators selling silent authentication face a conflict of interest.
* The safeguards and data limits that should attach to verification signals, including under the DPDP Act.
* What role telecom operators should play, and how much of the check should sit with the network.
* Why the direction names eight platforms, what test covers the ninth, and whether the list or the definition governs.
* Whether DoT should regulate internet services through telecom security rules at all.
* Less disruptive alternatives, including a composite risk index and targeted network-level verification.
* Documentation of key insights for broader public discourse and policymaker engagement.

**This was an open discussion with participants from organisations including:**

Info Edge, Sensorise, FLAME University, Broadband India Forum (BIF), Truecaller, Consumer Unity & Trust Society International (CUTS), Sahamati, Xiaomi, CyberQuotient, Cellular Operators Association of India (COAI), PLR Chambers, Bureau, Super.money, BowerGroupAsia, Cyber Cafe Association of India, Luthra and Luthra Law Offices, Imagine Marketing India, Airtel, and Shardul Amarchand Mangaldas & Co.

MediaNama hosted this discussion with support from Esya Centre.

## Executive Summary

SIM binding that binds the KYC-verified SIM to the WhatsApp or the Telegram account will be operational from January 1, 2027, according to the Department of Telecommunications directions to eight platforms, WhatsApp, Telegram, Signal, Arattai, Snapchat, ShareChat, JioChat, and Josh, in November 2025. This mandates the messaging platforms to keep every account tied to its registered SIM, stop serving users once that SIM is removed, swapped, or deactivated, and log web users out every six hours. Later, it was replaced with "risk-based" logouts with no stipulated time period.

**On technical feasibility of SIM binding:** There was near-unanimous agreement that a SIM binding check cannot establish what DoT needs it to establish. A messaging app can learn whether the registered card is in the device (presence), but not whether the operator still considers the line active (activity). Presence checks work without connectivity but pass a barred SIM on Wi-Fi; activity checks through CAMARA or OTP require connectivity and fail wherever Wi-Fi is doing the work.

**What could break if SIM binding goes live:** It can impact the hardest on people and businesses that rely on Wi-Fi where the telecom network might not reach, like the homes without signal, metro users, basement offices, single-phone households on borrowed connections, dual-SIM users, prepaid users whose number lapses, people in crisis for whom a number change is a safety measure, people abroad, in-flight connectivity, and shared devices.

For businesses, WhatsApp Business API, CRM integrations, multi-staff single-number operations, desktop sessions, and AI agents on servers all face disruption. In a survey of 353 businesses across 17 cities, 86% use the same number across multiple devices and 92% reach messaging through a laptop, desktop, or tablet, and 90.7% conduct at least a quarter of their customer interactions or orders over messaging platforms (Esya Centre, 2026). These are not marginal arrangements. They are how small firms that cannot afford a CRM stack run customer communication.

**If SIM binding can reduce fraud:** Participants argued that SIM binding would prevent only 2-3% of cybercrime. The fraud patterns that survive despite SIM binding include phishing, caller ID spoofing, OTP theft, SIM swaps, VoIP-based impersonation, virtual numbers, and email-based approaches. Scammers can ship a phone and a fraudulently KYC'd SIM overseas at trivial cost, and mule SIM holders are as available as mule account holders. The core problem in digital arrest scams is the mule account at the banking and payments layer, not the messaging layer; fixing it requires coordination between DoT, RBI, telcos, and banks, argued speakers.

**On what the mandate will produce instead:** The behavioural evidence runs against the direction's own purpose. In the same survey, 41% of consumers said they would acquire an additional SIM if the mandate were implemented, which multiplies the number of SIM-linked identities rather than consolidating them (Esya Centre, 2026). Meanwhile 59% of consumers and 81% of businesses said they do not believe SIM binding will make messaging platforms meaningfully safer from fraud, even though 87.2% of businesses reported being concerned about SIM-related fraud. The audience for this policy accepts the problem. It does not accept the fix.

In summary, the general consensus of the experts was that SIM binding is technically unworkable, practically causing unnecessary user friction and inconvenience with less or no reduction in overall cybercrime in India. However, the DoT has not published a threat model, a baseline, a measure of success, a cost estimate, or the criteria for coverage. The ideal thing to do now is to withdraw the directions and reissue them after proper public consultation, to address the issues raised in the discussion like fixing telecom KYC problems first, coordinating with RBI on mule accounts, and pursuing telco-side composite risk scoring and mandatory two-step verification as less disruptive and intrusive alternatives to SIM binding.

## Introduction

On November 28, 2025, DoT issued a direction to eight communication platforms: WhatsApp, Telegram, Signal, Arattai, Snapchat, ShareChat, JioChat and Josh. They were told to keep every account tied to its registered SIM, and to stop serving a user once that SIM is removed, swapped or deactivated. Platforms offering web or multi-device access were to log users out no later than every six hours, and to provide a QR code for relinking. The mandatory six hour logout requirement was later replaced with logouts based on "risk-based analysis" with "No specific time period has been stipulated for such logging out," according to the Parliamentary response given by MP Pemmasani Chandra Sekhar on April 2, 2026.

DoT passed this direction based on the Telecommunications (Telecom Cyber Security) Rules, 2024, as amended, which created a category called the telecommunication identifier user entity (TIUE) for services that use a mobile number to identify users or deliver a service.

The 90-day compliance window closed on February 28, 2026, with no platform having implemented the requirement. In April 2026, DoT extended the deadline to December 31, 2026, citing technical challenges that included testing and operating system updates. The requirement is now meant to be operational from January 1, 2027.

That is the sequence of events. The question underneath it is narrower, and this brief answers it in that order: whether a messaging platform can establish that the SIM registered to an account is still in the phone, and, if it can, whether that reduces the fraud the direction is meant to stop. The first is a question about layers. The second is a question about where fraud actually happens. The direction assumes the answer to both, and has not published the reasoning for either.

This brief draws on the November 2026 roundtable, MediaNama's December 2025 discussion of the same direction, the directions themselves and the parliamentary record, and the Esya Centre's empirical assessment of the mandate, which surveyed 2,033 consumers across 18 cities and 353 businesses across 17 cities between February and April 2026 (Esya Centre, 2026). Where a figure comes from that survey, the sample it rests on is stated, because several of its findings apply only to a subset of respondents, and the subset matters. The survey was also conducted before DoT replaced the six-hour logout with risk-based logouts, so its findings on forced logout describe the original requirement; they remain relevant because the replacement still terminates sessions without a published standard.

### What has changed since November 2025

The year between the two discussions changed the facts around the rule more than it changed the rule.

* **Reported changes to iOS operating system:** In December 2025, the central technical finding was that neither iOS nor Android would let an app read the SIM, which left SMS-based checks as the only implementable path. However, in October 2026, Apple reportedly made the changes needed for its platform to support SIM binding, after initially pushing back and preparing a representation to DoT.

* **Three Messaging platforms confirmed building SIM binding:** Meta confirmed in April 2026 that it was testing SIM binding for regular Indian users. Zoho's Arattai had confirmed a year earlier that it would implement and recently it announced that it would operationalise SIM Binding from November 30, a month earlier than the DoT's compliance deadline. Similarly, Telegram has also said that it was building features related to SIM binding.

  Reportedly, Signal did not respond to the notices, and Snapchat maintains the rule does not apply to it because it does not use phone numbers as the primary identifier and therefore rumoured to be exempted from the SIM binding mandate.

* **The six-hour logout was withdrawn through parliament statement:** The earlier blanket six-hour logout from web-based sessions has now been replaced with "risk-based analysis" with "no specific time period has been stipulated for such logging out."

* **Indian telcos offer silent verification:** In an October 2026 press release, Airtel said that Silent Authentication can replace OTPs. The company claimed that this could reduce cybercrime arising from SIM-swap fraud and social engineering attacks. Similarly, in a June 2026 press release, Vodafone Idea announced a partnership with Meta covering its communication and social media platforms, whose silent mobile verification could be used for "New user registration, Mobile number verification, Login and re-login, Account recovery and Authentication during security checks." Meanwhile, Reliance Jio already has the CAMARA-based Number Verification API, according to its plans announced at 2025 India Mobile Congress.

Two of these changes pull in opposite directions, and neither is a clarification. Apple's reported change removes the technical objection but not the legal one, and it moves the check inside the operating system, which makes the platform vendor a party to a telecom compliance obligation. The withdrawal of the six-hour logout removes the most visible harm of the original direction while leaving the mechanism in place under a standard nobody can read. The direction has been softened twice. It has not been made more precise once.

## 1. A messaging app can establish presence. It cannot establish activity.

**Yes, in the narrow sense, and that is the source of the trouble.** A messaging app can learn that the registered card is in the slot. It cannot learn, from the handset, whether the operator still considers the line live.

A messaging platform that has to establish a SIM's relationship to a device has three possible options, according to Kar. They are:

1. **Asking the operating system.** The app asks whether the SIM registered to the account is in the device. The answer is a yes or no, and nothing leaves the handset, so the check works with no cellular signal. It needs support from the platform vendor, which is what Apple's October 2026 change supplied.
2. **Asking the telecom operator through CAMARA.** CAMARA, the GSMA's interface for operator network services, lets an application ask the operator whether a SIM is active on the network. It needs connectivity and is a billable lookup.
3. **Send an OTP SMS.** The app or its backend sends a message to the number and reads the response on the handset, which is how many payment apps enrol a number. However, it needs telecom connectivity and it is a billable message therefore requiring the active telecom subscription.

The first check establishes SIM presence. The second and third establish SIM activity. This is important to note because presence and activity come apart in exactly the situations the direction is trying to target: a SIM can sit in a phone after the subscription has expired, so an inactive number can remain in use on the devices that hold it, possibly overseas, where some of these operations run from.

**A presence check cannot establish whether the SIM is still active on the operator's network:**
> "The problem here is, Nikhil, is that if you do that, you won't know whether this SIM is really active or whether it has been deactivated by the operator."
> — Parag Kar, independent consultant and telecom expert (November 2026)

Suman Kar of Banbreach made the same distinction the organising idea of his argument, that the important bit is not that a SIM is present but that it is active, meaning it has an active subscription.

The direction's silence on this point is not a drafting gap that a platform can resolve on its own. Choosing presence means a barred SIM on Wi-Fi continues to pass, and the account keeps working for someone sitting abroad. Choosing activity means messaging stops wherever a network cannot see the handset, which is the definition of a Wi-Fi-only session.

Parag Kar demonstrated the difference with a test he ran on his own bank application about a year before the second discussion. He kept the registered SIM in a dual-SIM iPhone and completed a transaction. He disabled the registered SIM in software and kept the second SIM active, and the application still worked. He replaced the registered SIM with an unrelated one, and it still worked. It stopped working only when the handset went into airplane mode. His conclusion was that the application was bound to the device and not to the SIM, because it did not care which SIM was in the slot, only that some SIM was there and not deactivated, and that airplane mode, not a SIM swap, was the only thing that broke it.

This can have two possible consequences. The first is that the comparison used to justify the rule, that payment apps already do this so messaging apps can, does not hold as DoT intends to implement SIM binding. Apps that use Unified Payments Interface (UPI) are device-bound, not SIM-bound, and it took a dedicated Apple interface, available only to apps certified by the National Payments Corporation of India (NPCI), to make that work on iOS.

**UPI is device-bound, not SIM-bound, and iOS needed a dedicated interface to make that work:**
> "Actually, that is the entire misconstruction about UPI supporting SIM binding. UPI actually supports device binding with SendSMS. Apple had to invent a whole new API, which they internally call the device binding API, in order to support UPI on iOS."
> — Anand Venkatanarayanan, Co-Founder, Deepstrat (December 2025)

Anand Venkatanarayanan of Deepstrat, who made this point in December 2025, also noted that the interface had to be created because the earlier SMS-based approach could be spoofed.

The second consequence could be that the banks and messaging apps face different incentives to impose user friction. A bank can require re-verification because money and liability are involved, and because regulation requires it. A free messaging application has neither the liability nor the regulation, and Venkatanarayanan's argument in December 2025 was that applying the same logic there would make most apps unusable without answering what the liability would be or who would bear it.

Arguing in the similar lines, Venkata Satish Guttula, a cyber security consultant at Allied Boston Consultants, added the failure mode inside the SMS path, that a message the app reads on the handset can be spoofed, so a device can present as SIM-bound without the SIM being present. The SIM mandate is not a silver bullet to fight cybercrime, he said in November 2025.

The eSIM question was raised in both discussions. Parag Kar's view was that an eSIM behaves like a physical SIM, because what matters is the subscriber credential the network checks, not the actual plastic SIM. The distinction matters because some of the current iPhones or Samsung phones sold in some markets have no physical SIM slot at all or only one physical SIM slot, making the users prefer an eSIM over the traditional SIMs.

There is a second layer to this that the discussion did not reach, and it is the reason the three options above are not three versions of the same thing. Esya Centre's assessment places SIM binding in the category of possession-based authentication, one of three accepted factors alongside something the user knows and something the user is (NIST, 2020, cited in Esya Centre, 2026). The direction binds exactly one of those three to an account, and it binds it at the point where the factor is weakest, because possession of a SIM is not proof of the person holding it. That is not an argument against multi-factor authentication. It is an argument that a single-factor control, applied universally and continuously, cannot do the work of an authentication system, and the direction never says which of the three implementations it is requiring, which means it also never says which factor it is relying on.

## 2. The direction's scope is undefined, and the eight-platform list is not a definition

A Telecommunication Identifier User Entity (TIUE) is a non-telecom entity in India that uses telecom identifiers, such as mobile numbers or device identifiers, to identify or authenticate users, regulated under the Department of Telecommunications' Telecommunication Cyber Security (TCS) Amendment Rules, 2025. Most of the consumer internet service in India identifies users by mobile number at some point, so the definition could potentially reach well past messaging apps.

That gap was the first legal question raised in December 2025, and it has not been closed. Nikhil Narendran, partner in the technology, media and telecom practice at Trilegal, walked through the two conditions in the direction: whether the entity provides an app-based communication service, and whether it uses a mobile number to identify users or deliver the service.

**The two conditions in the direction reach any app-based communication service that uses a mobile number:**
> "The main condition is whether you are providing an app-based communication service. If you are, then you are covered. The second condition is whether you are using a mobile number either to identify customers or to provide the service. These are the two conditions. So even if your name or your company's name does not appear here, you would still be covered."
> — Prasanth Sugathan, Legal Director, SFLC.in (December 2025)

As reported by MediaNama, WhatsApp had recorded more cyber crime complaints than any other platform in the first quarter of 2024, more than twice Telegram's, Instagram's or Facebook's, and over eleven times YouTube's, according to the Union Home Ministry's Indian Cyber Crime Coordination Centre. ShareChat and Josh, which received the direction, are short-video platforms with a messaging feature and offer Google logins; Instagram and Facebook Messenger, which did not, offer the same. Bumble requires OTP-based mobile verification when an account is created, and identifies a new user by number until they add another login.

No published criterion explains why these eight companies were served notices. Nikhil Pahwa, founder and editor of MediaNama, argued in December 2025 that there is no discernible, intelligible criteria defined under the law, the rules, or the directive on which the eight companies were selected, and nothing published since has supplied one.

The legal problem is not only about which platforms are covered. Prasanth Sugathan argued that DoT's only consideration should be the telephone number, and that anything beyond it comes within MeitY's remit, which makes an app-level obligation sitting inside a telecom security rule an instrument reaching past its own subject. Sugathan also made the procedural point that has not been answered: the mandate came by a directive that was not published in the gazette, went to eight named companies, and gave no route for a similar service to ask whether it is covered.

The amended rules themselves sharpen the mismatch. The Telecom Cyber Security Amendment Rules, 2025, notified on October 22, 2025, require a covered entity to validate mobile numbers through a mobile number validation platform established by the central government. The direction that followed in November requires continuous account-to-SIM binding instead. Those are two different mechanisms with two different data flows and two different responsible parties, and the difference has not been explained publicly (Esya Centre, 2026). The Broadband India Forum, whose members were in the room for the November 2026 discussion, has gone further and called the direction ultra vires and unconstitutional, on the ground that over-the-top communication services do not fall under the Telecom Act (Sanzgiri, 2026, cited in Esya Centre, 2026). IAMAI made the narrower version of the same objection in December 2025.

This is the part of the direction that a platform cannot fix by complying harder. A service that cannot determine whether it is in scope cannot build to scope, and a rule whose reach is defined by a list of eight names is a rule that will be re-litigated every time a ninth service appears.

### The rationale: what DoT says it is fixing

One of the DoT's stated problems is traceability of the cybercriminals. In its assessment, the link between a number and a messaging account is established once, at installation, and survives the removal, replacement or deactivation of the SIM. That leaves an account operating without a verifiable link to a subscriber, a device, or a telecom record, including call detail, cell-tower location and carrier logs, which law enforcement investigators rely on to trace the criminals. Among the direction's stated concerns are fraud run from overseas, digital arrest scams, and the use of messaging platforms to reach victims.

Kar's reading of the departmental logic was that DoT sees the messaging app as an entity that has detached itself from the telecom network, borrowing a number's identity while sitting outside the network's view, and is trying to pull it back.

The Cellular Operators Association of India (COAI) has made the same argument, and has separately argued that SMS OTP should be the primary authentication factor as the rules take effect. That position is worth stating plainly, because it is close to an admission: if SMS OTP is the primary factor, then the binding the direction mandates is a secondary check performed by parties who do not control the factor that matters.

The scale of the problem DoT is responding to is not in dispute. India recorded 28.15 lakh cybercrime cases in 2025, up 24% from 22.68 lakh in 2024, with financial losses reaching ₹22,495 crore (MHA, 2025, cited in Esya Centre, 2026). A government responding to a problem of that size is not being unreasonable in looking for a lever. The question is whether this is the lever, and the rest of this brief is about that.

## 3. What stops working

To put simply, wherever the telecom network does not reach, which is where Wi-Fi is doing the work on messaging apps, the loss lands hardest on people who rely on Wi-Fi to communicate.

The following edge cases were raised in both discussions and measured in the Esya survey. They are not hypotheticals: most of them are reported behaviour or stated intent from 2,033 respondents across 18 cities, drawn from urban and semi-urban areas across income groups, with 76% urban and 24% semi-urban, 41% earning between ₹10,000 and ₹25,000 a month and a further 35% between ₹25,000 and ₹50,000 (Esya Centre, 2026). That income profile is the reason the findings matter. The ability to buy a second device, hold a spare SIM or absorb a re-verification is a function of household resources, and this is the population least able to absorb it.

* **Homes and transit without signal.** Meghna Bal, founder and director of the Esya Centre, described her own flat in Delhi: "I am in one of those areas in Delhi where I get no signal in my house, so I'm pretty dependent on Wi-Fi for external communication." Metro users face the same condition underground, and so do basement offices, which she raised separately, "it's impossible to get in touch with them outside of Wi-Fi and WhatsApp."

* **Single-phone households on a borrowed connection.** A family whose only handset sits on a neighbour's hotspot, or on a local Wi-Fi network, is authenticated by a line the network cannot see. In the Esya survey, among respondents who experience poor connectivity, 48.9% said they borrow another person's phone or hotspot, 41.7% rely on Wi-Fi, and 30.6% use multiple SIMs (Esya Centre, 2026). These are the routine adaptations of people whose primary connection does not work, and every one of them is a way of being reachable without being on a line the operator can see.

* **Dual-SIM users.** The registered SIM failing while the second one works is the reason many people carry two. Under a presence check the account keeps working and the rule does nothing; under an activity check it stops, which is the opposite of what the second SIM is for.

* **Prepaid users whose number lapses.** A SIM with no balance stays in the phone and stays visible to the operating system while ceasing to be active on the network. "If they miss recharging the SIM or it expires, then their account access gets revoked. They get locked out," said Rohini Lakshane, a technologist and researcher, in December 2025, adding that elderly users in particular then lose "their essential contacts such as caregivers or doctors or banks" and face a "cognitive burden" in understanding validity rules they never had to learn.

* **People in crisis.** Lakshane's case was the person leaving an abusive household, or a survivor of stalking, for whom a number change is a safety measure and messaging is the route to help, a station, or a lawyer. "In that situation, they really can't be doing this switch over between one SIM and the other," she said.

* **Emergency access.** In the Esya survey, 98.8% of consumers said losing access to internet-based calling during an emergency because the registered SIM was unavailable would be extremely or moderately inconvenient, with 87.6% choosing "extremely" (Esya Centre, 2026). A near-unanimous answer to a question about emergencies is not a preference. It is a description of what people use the service for.

* **People abroad.** Among the businesses in the Esya survey with staff who travel internationally, only 33% rely on an Indian SIM with a roaming plan; the rest use a local SIM (26%), Wi-Fi only (24.7%), or a second number (16.4%), and the reasons are economic: nearly 70% said alternative arrangements save money, 55.1% cited the availability of Wi-Fi, and 42.9% said roaming plans are expensive or inflexible (Esya Centre, 2026). That 33% figure rests on a subset of 73 respondents, so it describes a direction of travel rather than a national rate, and the direction of travel is the point: the majority of travelling users have already arranged their connectivity so that they are not dependent on the Indian SIM. Students are the starkest case, since keeping an Indian SIM on roaming to hold an account open is a recurring cost with no benefit.

* **In-flight connectivity.** Long-haul Wi-Fi has no cell network behind it, so only the presence check can run, and the presence check is the one that does not answer the fraud question.

* **Shared devices.** A single handset used by four or five people, sometimes with two or three SIMs, is a normal household arrangement in lower-income homes, and it is a normal small-shop arrangement everywhere.

The pattern across these cases is not a list of exceptions to a working rule. It is that Indian users already maintain communication through redundancy, substitution and portability, and the direction removes the redundancy. Esya's reading of the same evidence is that resilience in communication comes from having substitute pathways rather than from any single channel working continuously, which is the established finding in the resilience literature (Bruneau et al., 2003; van Dijk, 2020, cited in Esya Centre, 2026). A rule that requires one pathway to work, in a country where that pathway frequently does not, is not a rule that improves security. It is a rule that converts an existing workaround into a compliance failure.

**Consumers and businesses would carry the cost of a service gap the state has not closed:**
> "Signal is not universal in India, and universal service obligations, I do not think, have been served to the extent they should have been. So if that is the case, then why should consumers be punished, essentially, and businesses, for something that is very unclear in terms of its returns on mitigating fraud?"
> — Meghna Bal, Founder and Director, Esya Centre (November 2026)

A counter-argument to this point came from one of the anonymous audience members in November 2026. The person argued that the rule may require binding only at login, not for continued use, in which case the network argument fails; that the direction does not mandate which form of binding a platform must choose; and that some forms of binding succeed on 97% to 98% of attempts. That is the strongest version of the case for the direction, and it deserves to be stated at full strength rather than dismissed, because if it were true the disruption would be confined to a single enrolment step.

Nobody could confirm any of it, because the government has not said what it requires. The three claims are testable and only DoT can settle them. If binding is at login only, the direction should say so, and the six-hour logout, withdrawn or not, should never have been in it. If platforms may choose the form, then the direction is not a technical standard and cannot be enforced as one, and the 97% to 98% figure applies to whichever form happened to be measured. The counter-argument is not answered by the record. It is suspended by it, and a mandate that leaves its own central mechanism suspended is the reason this brief has a section on what has not been answered.

### What it does to businesses

As illustrated above, the multi-device and various processes can also potentially impact the small businesses, including those that work with WhatsApp Business API and where messaging apps are integrated into customer relationship management (CRM) services.

WhatsApp for business runs on two models. An app tied to one number on one phone, and an interface, the Business API, tied to a number that software answers. Only the first has a handset in it. The Esya survey found 86% of businesses using the same business number across multiple devices and about 92% reaching messaging through a laptop, desktop or tablet. Of those, 75.6% have two or three people handling customer messages and 21.2% have four to ten. The reasons given for the arrangement are operational: 67.6% said it saves time, 59.6% said it lets them keep a single customer-facing number, 57.7% said it lets several team members work at once, and 56.8% said it speeds up service delivery (Esya Centre, 2026).

The cost of taking that away has been measured too, and it is not a cost in inconvenience. Of the 353 businesses surveyed, 82% said forced logout would be extremely or moderately disruptive to operations, 78% said restricting access to a single handset would be, and 83.5% said delays and operational errors would become likely under single-device access. The channels of disruption they named were slower customer response times (54.7%), a reduced ability to handle simultaneous interactions (48.7%) and difficulty coordinating across employees (47.6%). And the adjustments they expected to make were financial: 60.6% anticipated higher rental or workplace costs from keeping staff on site, 58.6% anticipated buying additional devices, and 55% anticipated hiring. More than three-fourths expected the financial impact to be extremely significant (46.5%) or very significant (29.8%) (Esya Centre, 2026).

Those are fixed costs, and fixed costs do not scale with revenue, which is why the burden falls hardest on the smallest firms and why the survey's respondent base, with 46% employing up to five workers and a further 33% employing six to ten, is the relevant one. The rule does not create a compliance department. It creates a recurring bill for handsets, floor space and staff, in firms that adopted messaging precisely because they could not afford the alternative.

* **One number, several staff.** "Even if there's like three or four people managing customer communications, everyone's kind of linked, logged into a session with that one number because you can't have like eight numbers across, you know, your customer communications," Bal said. "It's just not efficient."
* **The Business API.** "The entire API mechanism cannot work," Pahwa said, because "you can't have a SIM for running, let's say, a call center responding to, let's say, 10, 15 things or even agents responding to people over this."
* **Customer relationship management (CRM) and other integrations.** Suman Kar argued that "it's not just agents. APIs and CRM, you know, interconnects are also going to fail because they're linked to WhatsApp."
* **The owner's desktop while the registered device is away.** Parag Kar's question went unanswered in both rooms. He had asked what happens to the small business owner running desktop WhatsApp to close transactions or to communicate while being away from the registered phone.
* **AI Agents on servers.** A personal agent on a rented server has no SIM, argued Nikhil Pahwa. "I know it's a small number, but there are people who are increasingly deploying personal agents on servers based in different parts of the world and logging into their messaging apps, and that entire use case gets destroyed," Pahwa said.
* **Places where there is no telecom network.** Remote forest hotels with one Wi-Fi corner, film crews on location, news bureaus, rural clinics. "I really do think this is going to tank large parts of, you know, different sectors, particularly D2C," said Bal.
* **Basement practices.** Bal's example of lawyers operating from basements and a professional office with no signal and a Wi-Fi connection is a compliant, ordinary business that the rule makes unreachable.

Prasanth Sugathan also described receiving High Court interim orders on WhatsApp from a court number automatically. Nikhil Narendran called the web-session requirement "probably the most ridiculous part of that direction", because "it completely kills user experience and takes away the benefit of having a web log-in for any of these apps." The six-hour version of that requirement has been withdrawn. The session limit has not, and it now sits inside a risk analysis that has not been published.

The API exemption deserves its own sentence, because it is where the direction's logic turns on itself. Pahwa's argument in November 2026 was that if API use is exempted, the entire API mechanism still cannot work, since there is no SIM to bind a call centre to, and if there is an exemption for API use, the fraudsters will start using the API for fraud. A mandate that exempts the channel businesses depend on creates a compliant path for industry and an equally open path for everyone else. That is not a loophole in the rule. It is the rule's shape.

## 4. What SIM binding will not stop

The general consensus during the discussion was that SIM binding wouldn't solve the bigger cybercrime problem of India. However, SIM binding could only solve SIM swap-based scams, argued a cybersecurity expert.

Ritesh Bhatia, founding director for cyber incident response and investigations at V4Web Cybersecurity, who works with victims, argued that the percentage of crimes that would be reduced because of SIM binding is very minimal, and put it at no more than 2% to 3% of cybercrime.

Against a baseline of ₹22,495 crore in reported financial losses in 2025, that range is the whole of the direction's claimed benefit (MHA, 2025, cited in Esya Centre, 2026). It is not nothing. It is also not a national security measure, and the direction has never been presented as anything smaller.

Bhatia also argued that the SIM binding alternatives like compulsory two-step verification would do the same job, because "the two-step verification is something that doesn't come on an SMS. It stays in your head forever" and therefore the potential SIM swap scams might reduce. That is a comparison the department has not made, and it is the relevant one: two mechanisms, one of which costs nothing to the user and does not depend on the hardware layer, producing the same reduction.

MediaNama's December 2025 discussion on the impact of SIM binding also identified the fraud patterns that would survive the rule untouched, and none of them involve a messaging account running without a SIM in the phone. Some of them are:

* Phishing.
* Caller ID spoofing.
* OTP theft.
* SIM swaps.
* VoIP-based impersonation.
* Virtual numbers, international numbers and eSIMs.
* Email links and email-based approaches.

**India's fraud problem is not a technical problem**

In 2026's discussion, Suman Kar, a cybersecurity researcher and chief executive of Banbreach, argued that the fraud problem in India is a social problem rather than a technical problem that calls for a technical solution, like SIM binding. His point was about timing rather than technology: the fraud works by catching people when they are least able to resist, on the way to work or at the end of the day, and no binding of a SIM to an account changes when a person is tired or frightened.

During the roundtable, the discussion also focused on what else the fraudster could do in the process of adoption to SIM binding that wouldn't hinder the scams. Bhatia, who interacts with victims of frauds professionally, argued that they'd ship the smartphone along with the fraudulently KYC'ed SIM card overseas if required, and that this would be "equivalent to me buying a dark chocolate" when compared to the "crores of rupees" that he might earn when the scam succeeds.

**A scammer will ship the handset along with the mule SIM:**
> "For scammers, this is how it is: they'll just buy a phone, they'll take the SIM card with them, and that's it. Even with all this SIM Binding, we're assuming they're using WhatsApp Web through an Indian number. No, they have their own phones and their own SIM cards, and for them the cost of a smartphone is peanuts. So they'll say, 'Okay, big deal.' Again, just like you have mule accounts in banks, you also have mule SIM card holders. They'll just tell one watchman, 'Hey, go buy this,' and that's it. Now the SIM is in some person's name, he's done the KYC, and the SIM along with the device is shipped to, say, Bangladesh, Burma, Laos, Cambodia, wherever the new scam centers are coming up."
> — Ritesh Bhatia, Founding Director, V4Web Cybersecurity (November 2026)

That is the same adaptation the Esya assessment describes as regulatory arbitrage: restrictions applied to one channel move activity to a less regulated channel rather than removing it, so a rule that binds accounts on eight named platforms redirects the operation rather than ending it (Fleischer, 2010, cited in Esya Centre, 2026). The fraud networks the direction is aimed at are also not primarily domestic device configurations. Transnational operations in Southeast Asia run at industrial scale, and cybercrime-as-a-service markets sell phishing kits, compromised credentials and AI-enabled impersonation to anyone who wants them, which lowers the cost of entry and removes any dependence on a particular platform's authentication rules (Europol, 2024; INTERPOL, 2024; WEF, 2025, cited in Esya Centre, 2026).

The more precise version of Bhatia's estimate is a question about where in the fraud chain the control sits. Esya's assessment organises this by attack surface: the human surface, meaning trust, authority, urgency and fear; the credential surface, meaning passwords, OTPs, tokens and recovery codes; the device surface, meaning compromised handsets, malware and remote access tools; and the identity surface, meaning weaknesses in verification, registration and account attribution. On the international threat evidence, human manipulation and credential compromise recur across the largest share of fraud, while identity weaknesses matter most in specific categories such as SIM swap fraud and identity misuse, and contribute moderately overall (NIST, 2020; Europol, 2024; INTERPOL, 2024; Verizon, 2025, cited in Esya Centre, 2026).

SIM binding is an identity-surface control. Set against that map, it is not a wrong control. It is a control aimed at the surface that carries the smallest share of the loss, applied to every user in the country.

Two findings from the same assessment make the point without any estimate at all. First, in 2024 approximately 87% of successful breaches were attributed to the theft or misuse of session tokens, a technique that bypasses multi-factor authentication and operates at the application and browser layers, which means it operates independently of whether a SIM is present (Obsidian, 2026, cited in Esya Centre, 2026). Second, device-level compromise defeats the check by construction: the Digital Lutera malware suite uses the LSPosed framework to manipulate the operating system at root level, which lets an attacker forge hardware identifiers and intercept SMS messages, so an account can be registered and controlled on a remote device while the victim's SIM sits untouched in the victim's phone (CloudSEK, 2026, cited in Esya Centre, 2026). An attacker who controls the operating system does not need to remove a SIM. He needs the app to ask the operating system, which is the option Apple's October 2026 change makes available.

The KYC point is where the direction's own logic is weakest, and it is also where the discussion was most direct. DoT's case is that binding ties an account to a verified subscriber. That case assumes the verification is sound. The Indian School of Business study reviewed in the Esya assessment found otherwise: telecom operators frequently do not verify the information a subscriber provides against government repositories such as Aadhaar or mParivahan at onboarding, point-of-sale agents frequently bypass identity verification during SIM issuance, and as many as 89% of alternate subscriber numbers are not Aadhaar-linked, which lets a third party's number be used for OTP authentication (Gangwar et al., 2025, cited in Esya Centre, 2026). Where fraud begins at issuance, strengthening the link to the issuance record strengthens the link to a record that is already compromised.

That is why the KYC recommendation in this brief is not a deflection. If a fraudulent SIM is sold with valid KYC, then binding an account to that SIM produces a fully compliant account belonging to nobody, and the direction has added a step for the fraudster and a step for everyone else.

The evidence on how users read all this is the part DoT should find hardest to dismiss. In the Esya survey, 59% of consumers and 81% of businesses said SIM binding would not make messaging platforms meaningfully safer, while 87.2% of businesses reported concern about SIM-related fraud (Esya Centre, 2026). Concern about the problem and disbelief in the solution are not the same position, and this audience holds both at once. They are not indifferent to fraud. They have concluded that this instrument does not reach it.

## 5. What would work instead

Experts argued that telecom operators and the RBI could have more control to prevent cybercrimes than the messaging applications, like using the risk indicators. Parag Kar's formulation was that the mobile operator has the capabilities and should be the one controlling this, rather than the burden being passed to app providers.

That is not a jurisdictional preference. It follows from where the data is. A **composite risk index** works because the operator already knows the age of a number, how often its KYC has been modified, whether it is on a revocation list, whether it has been swapped, and where it is. Aggregated, those signals rank lines by risk without asking anything of the user.

Anand Venkatanarayanan made the case in December 2025 that almost all the data a composite risk index needs is already with the telecom operator, that many banking applications and some UPI apps already use a version of one, and that it is perfectly possible to build one without involving SIM binding for cybercrime at all. The design difference is what matters: a risk score that rises triggers a step, a re-verification, a hold on a session, a flag to the bank, instead of a permanent mandate pushed on all users.

However, such interventions come with a few caveats:

* **Risk scoring is probabilistic and will be wrong sometimes.** "The nature of any risk indicator is that it is probabilistic and it has failure zones and failure rates," Venkatanarayanan said. A composite index without a grievance route is the same problem in a new form.
* **The potential surveillance cost.** Any system that ranks users by network behaviour can be pointed at other questions. Experts raised concerns about continuous monitoring that might lead to potential surveillance of the users. The same argument can be applied to the risk-based logouts, which nobody can describe because the criteria that DoT wishes to implement have not been published.
* **Network slicing can solve, but can conflict with net neutrality.** Some of the proposed fixes can also conflict with other policies. Kar offered 5G network slicing as "it gives an app a specific path, a logical path, which does not go through the public internet." Arguing against this proposed solution, Pahwa said that such an approach would violate net neutrality principles.

The second alternative costs nothing and is available now. Bhatia's argument was that compulsory two-step verification would do what SIM binding is meant to do, because a verification code that does not arrive by SMS is not exposed to a SIM swap, the credential stays with the user, and there is no hardware dependency at either end. It requires no operating-system support, no operator lookup, no per-check billing, and no change to how a household shares a handset.

The third is not a control on messaging at all. Bhatia described a digital-arrest scenario in which the victim transfers money and the transfer lands in a mule account, not in the number or the messaging app, and argued that the regulation should focus where and how the money flows rather than on the channels where the fraud may happen. He put the counterfactual directly: if there were no mule accounts, or the number of mule accounts was reduced, the mandate would not be needed. His conclusion was that fixing the problem requires coordination across the DoT, the RBI, the telecom operators, the banks, and only then the messaging platforms.

Bal argued that KYC verification, whether for a bank account or a phone number, happens at the bank or telco level, so those entities are better placed to enforce identity-based restrictions than a service provider one layer removed from that verification. The point generalises: the further the obligation sits from the record it depends on, the weaker the enforcement and the higher the false positive rate, because the party doing the check cannot see the reasoning behind the record it is checking against.

Esya's own assessment arrives at four conclusions that line up with these: fraud-prevention measures should target the dominant mechanisms rather than restricting access; regulation should preserve communication continuity and multi-device functionality; more weight should go to upstream controls such as KYC, SIM issuance and mule-account networks; and interventions of this scale should be accompanied by ex ante evaluation of their costs as well as their benefits (Esya Centre, 2026). Four recommendations from the other side of this argument, reaching the same place the roundtable reached, is worth noting: the disagreement is not about whether there is a fraud problem. It is about which instrument reaches it.

## Recommendations

Despite it being over a year since DoT's SIM Binding mandate was issued and just over a month and a half until its implementation, there is still ambiguity surrounding SIM binding that DoT has yet to answer. Across the two discussions, the unanswered questions were consistent: why no wider consultation was held and whether an impact assessment was done on the loss of access and the disruption to small businesses; whether DoT has jurisdiction over apps at all, or only over the telephone number; what the threat model is and how widespread the problem is; what share of fraud actually runs through WhatsApp Web or a messaging session; whether anyone has modelled this mechanism against the alternatives; what success would look like and who would evaluate it; why the documented gaps in telecom KYC are not the first target; why the order is not published in the gazette; why these eight companies and not others; and what data would feed the risk score and who would have access to it.

The six recommendations below follow from those questions in the order they need to be answered: justify the intervention, fix the upstream weakness, choose a proportionate instrument, settle the scope, constrain the data, and account for the cost.

1. **Publish the threat model, the scale of the problem and the measure of success.** A published threat model would require DoT to specify the fraud problem SIM binding is meant to address, the scale of that problem, and the share of cybercrime expected to be prevented. None of these are currently clear from DoT's side, and without them the mandate cannot be evaluated even after it takes effect. Suman Kar's question, what percentage of cybercrime runs through these channels and what percentage this mandate would mitigate, is the minimum a rule of this reach has to answer before it takes effect, and no one in either room expects a hundred percent.

2. **Fix telecom KYC and point-of-sale verification before SIM binding, and coordinate with RBI and I4C on mule accounts.** DoT's SIM binding assumes the KYC is flawless and accurate. As long as fraudulent KYC SIMs are sold on the market, the cybercrime would still persist even in the popular digital arrest cases or other cybercrimes, and the evidence on POS agents bypassing verification and on Aadhaar-unlinked alternate numbers says the assumption does not hold. Scams like digital arrests, which SIM binding is intended to address, ultimately persist because of mule accounts, so the core problem is at the banking and payments layer, not at the messaging layer. Either the Ministry of Home Affairs' Indian Cybercrime Coordination Centre (I4C) or the DoT should coordinate with the RBI and banks to address it through stronger KYC verification, mule-account detection and transaction monitoring, rather than by requiring communication apps to detect the fraudulent user or the fraudulent activity.

3. **Replace the mandate with a telco-side composite risk index, and mandate two-step verification on messaging platforms.** Telecom operators already hold the data most relevant to fraud detection, like the age of the SIM, KYC history, revocation status, location-change patterns, and other network-level signals, which can be aggregated into a composite risk score and shared with apps so that platforms can assess risk in real time and take proportionate action. Mandatory two-step verification on messaging platforms would solve what SIM binding might be intending to solve at no additional cost to the user or the messaging app, and without depending on OS-level SIM access, repeated "continuous" OTP checks, or silent telco verification. Both alternatives require a published grievance route and a published standard, because a risk score with no appeal is the same problem in a new form.

4. **Define TIUE coverage by published criteria, and publish the risk-based criteria for web logouts.** The TIUE definition is drafted broadly enough to potentially include any internet-based service that uses a mobile number to identify users or deliver services, yet the directions have gone only to a named set of platforms, leaving it unclear whether the framework is limited to messaging services or extends across the wider internet ecosystem. DoT, in coordination with MeitY, should state the test that determines coverage, publish the list of entities covered, and give a platform a route to ask whether it is in scope. Separately, while MP Pemmasani Chandra Sekhar's response confirms that six-hour mandatory logouts for web-based sessions are being replaced with logouts based on "risk-based analysis" with no specific stipulated time period, it is still unclear what the risk-based analysis will actually entail and cover. DoT should publish the full risk-based criteria for logging users out.

5. **Set data minimisation and retention limits for the signals the check produces.** SIM status checks and user risk profiles that rely on telco verification, or on location or device history, create a record, raising privacy, data-retention and surveillance concerns. DoT and MeitY should specify what may be retained, for how long, for what purpose, who may access it and when it must be deleted, consistent with the DPDP Act and Rules. This is necessary because the alternative, maximising data collection to make SIM binding work, runs against the principle of data minimisation. The risk-based logout makes this more urgent, not less, because it requires a risk determination whose inputs nobody outside the platforms has seen.

6. **Publish the cost of each check, and state who bears it.** Before the rule takes effect, DoT should publish the per-check cost, along with the volume of checks implied by the proposed 24-hour interval, and whether the cost falls on users, platforms or operators. Since DoT's SIM binding is iterative and requires scale to cover all the users, DoT should clarify the pricing of the SIM binding implementation and who should bear it, together with the stated reasoning for why they should bear it. A mandate that is billed per lookup, to operators who sell the lookup, invites a conflict of interest that only a published price and a published payer can settle.

Taken together, these six recommendations are the case for withdrawing the directions and reissuing them after public consultation. DoT had a year between the direction and the extended deadline and did not use it for productive public consultations. The Sanchar Saathi pre-installation direction was withdrawn after public pushback, which shows the department can reverse its course when the technical and privacy concerns do not hold to the proportionality test, which calls for hard-testing the SIM binding mandate against cybercrime in India. Nothing in this brief argues that DoT should do nothing about digital arrest fraud. It argues that the instrument should be chosen after the problem is measured, not before.

## Conclusion

The two discussions, a year apart, arrived at the same place from different directions. On technical feasibility, a messaging app can establish that the registered card is in the phone and cannot establish that the line is active, and the direction does not say which of the two it wants, which means platforms implementing it in good faith will implement different things and DoT will have no standard against which to check any of them. On scope, the definition reaches far past the eight companies that received the notice, and no published test explains the list. On cost, the burden falls on the users with the least redundancy and on the firms with the least capital, which in India is most of them. On fraud, the control sits on the attack surface that carries the smallest share of the loss, and the largest vectors, session theft, credential compromise and social engineering, are untouched by it.

None of this makes SIM binding an illegitimate idea. It makes it an unmeasured one. A direction that binds a national communication layer to a single hardware credential, in a country where the network does not reach everywhere, should arrive with a threat model, a baseline, a cost and a sunset. This one arrived with a deadline, and the deadline has been extended once already without any of the four appearing.

The proportionality question is not rhetorical, and it is the one the department still has to answer: whether the fraud this prevents is large enough, and the access this removes small enough, to justify applying it to every messaging account in the country. On the record available, the first is estimated at 2% to 3% and the second is measured in the millions of people who reach the internet through a connection the operator cannot see. Until DoT publishes the numbers behind its own decision, that comparison is the whole of the public record, and it points the other way.

## Reference materials

**Essential Reads:**

* It's Not Just Sanchar Saathi, New SIM-Binding Rules Could Change How Messaging Apps Work in India [[Read](https://www.medianama.com/2025/11/223-dot-sim-binding-directions-to-whatsapp-and-telegram/)]
* What Is SIM Binding and What Does It Actually Do? #NAMA [[Read](https://www.medianama.com/2025/12/223-sim-binding-unworkable-for-apps/)]
* Esya Survey finds SIM binding may disrupt business, but will it stop fraud? [[Read](https://www.medianama.com/2026/10/223-survey-sim-binding-disrupt-business-fraud/)]
* Video: Impact of SIM Binding on Social Media, December 12 #NAMA [[Read](https://www.medianama.com/2025/12/223-impact-of-sim-binding-on-social-media-video/)]
* Event Report: Impact of SIM Binding on Social Media, December 12, #NAMA [[Read](https://www.medianama.com/2025/12/223-event-report-impact-of-sim-binding-on-social-media/)]
* Govt extends SIM binding deadline amid technical challenges [[Read](https://www.medianama.com/2026/04/223-dot-sim-binding-deadline-extended-dec-2026/)]
* WhatsApp confirms SIM binding testing for regular Indian users [[Read](https://www.medianama.com/2026/04/223-whatsapp-sim-binding-testing-regular-indian-users/)]
* Arattai mandates SIM binding from November 30, 2026. [[Read](https://www.arattai.in/blog/sim-binding-on-arattai.html)]
* Apple has made the 'necessary changes' to implement SIM Binding on iOS: report [[Read](https://www.medianama.com/2026/10/223-apple-necessary-changes-sim-binding-ios/)]
* SEBI Suggests SIM Binding, Biometrics to Curb Fraud [[Read](https://www.medianama.com/2025/02/223-sebi-proposes-sim-binding-biometrics-secure-trading-environment/)]
* Telecom Cybersecurity Rules, 2024 [[Read](https://www.medianama.com/wp-content/uploads/2024/11/notified-telecom-rules-Copy.pdf)]
* Telecom Cybersecurity Amendment Rules, 2025 [[Read](https://egazette.gov.in/WriteReadData/2025/267074.pdf?ref=static.internetfreedom.in)]
* Rethinking India's SIM Binding Directive: An Empirical Assessment, Esya Centre, October 2026 [[Read](https://www.medianama.com/2026/10/223-survey-sim-binding-disrupt-business-fraud/)]

**Technical feasibility:**

* True SIM Binding For Message Apps May Be Technically Infeasible: Experts [[Read](https://www.medianama.com/2025/12/223-sim-binding-message-apps-technically-infeasible-experts/)]
* Can Messaging Apps Implement SIM Binding Without OS Provider Support? [[Read](https://www.medianama.com/2025/12/223-sim-binding-guidelines-os-providers-messaging-apps-impact-users-india/)]

**Access and business use:**

* From Cafés To Offices, How SIM Binding Directions Could Turn Messaging Into A Chore [[Read](https://www.medianama.com/2025/12/223-sim-binding-directions-messaging-chore/)]
* What Are the Real-World Use Cases That SIM Binding Restricts? #NAMA [[Read](https://www.medianama.com/2025/12/223-real-world-use-cases-sim-binding-restricts-nama/)]
* Apps To Deactivate Mobile Numbers That The Govt Flags For Financial Fraud [[Read](https://www.medianama.com/2025/12/223-apps-deactivate-mobile-numbers-govt-flags-financial-fraud/)]
* Explainer: Meta is testing AI agent integration on WhatsApp. Here is what it means [[Read](https://www.medianama.com/2026/09/223-meta-ai-agent-whatsapp/)]
* Govt Drops Sanchar Saathi Pre-Installation Directive, But What About the SIM Binding Rules? [[Read](https://www.medianama.com/2025/12/223-sanchar-saathi-pre-installation-directive-future-sim-binding/)]

**SIM Binding and Telecom:**

* COAI Asks For 24×7 SIM Binding For OTT Messaging Apps [[Read](https://www.medianama.com/2025/08/223-coai-sim-binding-ott-messaging-apps/)]
* SMS OTP Should Be Primary Authentication Factor As SIM Binding Rules Take Effect: COAI [[Read](https://www.medianama.com/2025/12/223-sms-otp-primary-authentication-factor-sim-binding-coai/)]
* Flaws in COAI's statement supporting DOT's SIM Binding Order [[Read](https://www.medianama.com/2025/12/223-coai-sim-binding-dot-order/)]
* Alternatives To SIM Binding: What Telecom Operators Can Do to Prevent Digital Fraud? #NAMA [[Read](https://www.medianama.com/2025/12/223-telecom-operators-digital-fraud-sim-binding-nama/)]
* Airtel IQ Gateway takes enterprise messaging into its own network: what we know and don't [[Read](https://www.medianama.com/2026/10/223-airtel-iq-gateway-messaging-network/)] [[Press release](https://www.airtel.in/press-release/10-2026/airtel-business-launches-iq-gateway-indias-first-business-communications-platform-with-telco-grade-network-intelligence-for-safe-enterprise-messaging/)]
* Vodafone Idea and Meta partner to bring SIM Binding-based silent verification for authentication across WhatsApp, Facebook and Instagram [[Press Release](https://www.myvi.in/content/dam/vodafoneideadigital/StaticPages/PressReleases/2026/Press-Release-Vi-&-Meta-Partner-to-Deliver-Seamless-Verification-for-Vi-Users.pdf)]
* Airtel, TRAI push cross-platform and sectoral signal sharing to fight spam and fraud [[Read](https://www.medianama.com/2026/09/223-airtel-trai-cross-platform-signal-sharing-spam/)]
* TRAI changes telecom interconnection rules, mandates shift to IP in 3 years [[Read](https://www.medianama.com/2026/11/223-trai-telecom-interconnection-rules-ip-shift/)]
* Why Apple, Google & Samsung Opposed the Sanchar Saathi Directive? [[Read](https://www.medianama.com/2025/12/223-apple-google-samsung-sanchar-saathi-directive/)]

**Fraud and Scam:**

* Why Not Bumble and Tinder? Unpacking The Vagueness and Broad Scope of DoT's SIM Binding Mandate #NAMA [[Read](https://www.medianama.com/2025/12/223-bumble-tinder-vagueness-broad-scope-dots-sim-binding/)]
* Why is a scammer the best fintech founder in the world? #NAMA [[Read](https://www.medianama.com/2023/03/223-fraud-stack-lucrative-than-fintech-nama/)]
* Will Mobile Number Validation Solve The Fraud Problem? #NAMA [[Read](https://www.medianama.com/2025/08/223-mobile-number-validation-fraud-problem-nama/)]
* Duplicate SIM exposes a structural flaw in UPI, Karnataka HC ruling shows [[Read](https://www.medianama.com/2026/06/223-duplicate-sim-structural-flaw-upi/)]
* Karnataka HC directs telecom operators to review how SIM cards are activated without customers' consent [[Read](https://www.medianama.com/2026/10/223-karnataka-hc-unauthorised-sim-activation/)]
* Who is liable when an OTP-secured transaction turns into fraud? [[Read](https://www.medianama.com/2026/06/223-liable-otp-secured-transaction-fraud-onus-customers/)]
* DoT disconnects 88 lakh mobile connections using AI tool [[Read](https://www.medianama.com/2026/07/223-dot-disconnects-88-lakh-mobile-connections/)]
* How did WhatsApp turn 17 govt. flags into 9,400 digital arrest scam bans? [[Read](https://www.medianama.com/2026/04/223-whatsapp-9400-scam-account-bans-government-flagged-17/)]
* AI Must Evolve as an Infrastructure to Combat Real-Time Financial Fraud, Experts Say [[Read](https://www.medianama.com/2026/02/223-ai-infrastructure-combat-real-time-financial-fraud-experts/)]
* Research Paper: STIR/SHAKEN: A Cocktail of Cryptographic Clumsiness [[Read](https://eprint.iacr.org/2026/2772)]

**Data protection, privacy, and safeguards:**

* DoT's MNV Platform: How It Affects Data Security, User Rights & Privacy in India #NAMA [[Read](https://www.medianama.com/2025/08/223-dot-mnv-platform-data-security-user-rights-privacy-in-india-nama/)]
* Telecom Regulations for Mobile Number Validation Violate Telecom Act, Says IAMAI; MediaNama's Take [[Read](https://www.medianama.com/2025/08/223-mobile-number-validation-telecom-act-iamai-medianama-take/)]
* DoT mandates biometric checks for SIMs: What changes for users and operators? [[Read](https://www.medianama.com/2026/08/223-dot-biometric-identification-mobile-sims/)]
* Lowdown: DoT brings facial checks to SIM issuance, orders daily photo downloads [[Read](https://www.medianama.com/2026/08/223-dot-nine-sim-limit-subscriber-photos/)]

[**MediaNama**](http://medianama.com) **is the premier source of information & analysis on Digital Policy in India.** We focus on key issues like privacy, data governance, fake news, misinformation, cybersecurity, cyber diplomacy, digital payments policy, Net Neutrality, intermediary liability, website blocking, internet shutdowns, data localisation, e-commerce policy, IoT, content regulation and censorship, among others.

**Our mission is to help build a digital ecosystem which is open, fair, competitive, and global.**

On MediaNama.com, our reportage attracts a readership of policy professionals, government officials, Members of Parliament, startup founders and business leaders, as well as investors with an eye on policy developments shaping the future of the Internet in India.

MediaNama's events enable meaningful conversations for a high quality and curated audience to discuss opportunities, challenges and issues that they care about, in a manner that helps in building capacity. The fact that they are among peers with similar depth of understanding, and come at the same issues from a different point of view, ensures that our audience keeps coming back for more.

**Nikhil Pahwa | Founder & Editor | nikhil@medianama.com**

[MediaNama.com](http://www.medianama.com) | [Twitter](http://twitter.com/medianama) | [Facebook](http://facebook.com/MediaNama) | [YouTube](http://youtube.com/user/medianama) | [LinkedIn](http://linkedin.com/company/medianama)
Subscribe to [Telegram](http://t.me/medianama) | [Newsletter](http://j.mp/mnNEWS)
