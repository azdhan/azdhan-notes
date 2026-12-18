**

# What stops working when DoT’s SIM binding goes live, and the technical reasons behind it #NAMA

"If messaging platforms lock out everybody using the Wi-Fi, they will create such a big problem in the country that the government of India has to undo their directive, just like [what they did for Sanchar Saathi](https://www.medianama.com/2025/12/223-apple-google-samsung-sanchar-saathi-directive/). It's never going to happen. I'll tell you very clearly. You have to let WhatsApp work in the Wi-Fi area also. Otherwise, the purpose of WhatsApp is lost out," Parag Kar, an independent consultant and telecom expert, said at an [online MediaNama discussion](https://www.youtube.com/watch?v=hF--L220kaM&t=7137s&pp=ygUJbWVkaWFuYW1h) on the technical issues with SIM binding on November 13, 2026.

Parag Kar was referring to the  Department of Telecommunications' (DoT) [November 2025 SIM binding mandate](https://www.medianama.com/2025/11/223-dot-sim-binding-directions-to-whatsapp-and-telegram/), which is going to be implemented from [January 2027](https://www.medianama.com/2026/04/223-dot-sim-binding-deadline-extended-dec-2026/), as the extended deadline ends on December 31.  The SIM binding mandate directs the select communication applications that use telecom numbers to identify the users under the [Telecommunications (Telecom Cyber Security) Rules, 2024](https://www.dot.gov.in/static/uploads/2026/10/4942fd5009e1be49adf1cfb3a8fa6ff8.pdf). The apps that use mobile numbers to identify users and let them login or sign up through phone numbers are called telecommunication identifier user entities (TIUEs).

During the discussion, multiple speakers have emphasized how SIM binding would break various use cases including personal use as well as business use cases, including the inability to use WhatsApp or telegram when there is no telecom signal or accessing AI agents when the user's on the move, especially for international travel Without an active roaming plan br basic web-based sessions that would break if the risk-based logout sessions fails and logs out a legitimate user. 

At the MediaNama discussion, Parag Kaur, the telecom expert, also explained to us how SIM binding works and why a few use cases listed below would fail if SIM binding directions are implemented as DOT's original notice in November 2025.

An app can verify a SIM in three ways, as Kar sets them out, and each needs something different from the handset and the network.

1. Ask the operating system whether the registered SIM is still in the phone. "You can do it by dipping into the phone itself," Kar said, and it needs support from both platforms: "you need the Android support as well as you need iOS support." This is the only check that works with no cellular signal, because nothing leaves the device.
    
2. Ask the operator, through GSMA CAMARA. Kar described it as the interface that will go to the operator to establish whether a SIM is live on the network: "It will go to the operator and you will check from the operator whether this SIM is legal or is supposed to be enabled into the network." He called it "the standard GSMA protocol". It needs a network and a billable lookup.
    
3. Send an SMS from the handset to the operator at registration, which is how many payment apps enrol a number. It needs a network and a billable message.
    

When considering Wi-Fi-only use cases, only the operating system assisted methods of SIM binding would work. However, even with OS-level checks, the messaging application could only check the presence of the SIM but not the status of the SIM, he pointed out.

"The problem here is, Nikhil, is that if you do that, you won't know that whether this SIM is really active or this has been deactivated by the operator… Suppose, he's on a Wi-Fi network. And, WhatsApp is checking, checking, checking. Oh, SIM is present. SIM is present, right? How does it know that the SIM has been deactivated and the guy is sitting outside India if he's on a Wi-Fi network?"  
— Parag Kar

Suman Kar, a cybersecurity researcher and chief executive of Banbreach, made the same distinction, arguing that "the important bit here is not that a SIM is present, but the fact that a SIM is active, as in it has an active subscription". The two questions are not versions of each other.

- A presence check asks whether the card is in the slot, which could be answered by the device’s OS– if it allows.   
    
- An activive status check asks whether the operator is providing active connection to the telecom subscriber, which can only be inferred using telecom-methods, like OTPs or [proposed silent authentications.](https://www.medianama.com/2026/11/223-dot-clarifies-sim-binding-24-hour-checks/#:~:text=Telcos%20and%20silent%20mobile%20verification%3A%C2%A0)  
    

The original notification required continuous checks, and Kar was clear that "continuous check means check after registration" rather than the one-time check a payment app runs when it enrols a number. While the original directions mandated continuous linkage without defining the term “continuous” or specify how frequently apps must check for the SIM card, a close source who is familiar with the SIM binding implementation [told MediaNama](https://www.medianama.com/2026/11/223-dot-clarifies-sim-binding-24-hour-checks/) that DoT had issued a clarifying note that messaging apps should periodically check for the SIM for every 24 hours.

The list that follows is not a list of edge cases in the ordinary sense. It is a list of the places where the network does not reach, which is where Wi-Fi is doing the work.

1. A home with no telecom signal that is dependent on WiFi internet.

During her opening presentation, Meghna Bal,founder and director of Esya Center, who is also the author of a research report on SIM binding, said that she lives in Delhi’s region where the telecom network is practically zero. She argued that since there is no SIM binding, she could use WhatsApp and Telegram on her Wi-Fi and argued that this would disrupt her workflow if SIM binding is implemented as intended by Devotee in its November 2025 directive.

"I am in one of those areas in Delhi where I get no signal in my house, so I'm pretty dependent on Wi-Fi for external communication."  — Meghna Bal

She further argued that households that do not have multiple telecom connections which possibly depend on hotspot connections would also be impacted because of SIM binding if users are not able to use WhatsApp  or Telegram if they have inactive SIM or out of data packs. 

"A family has no signal from its registered SIM, and typically you have, in a lot of situations, you'll have one-phone households where everyone's sharing a phone. They may be using, let's say, a local Wi-Fi network, or someone else's hotspot who may have a signal."  — Meghna Bal

2. The dual SIM problem: SIM presence versus SIM activity

"The other consideration is dual SIM users, which again is very, very prevalent in India. What is going to happen to them if your registered SIM is not working but your other SIM is? Does that give you a fallback, which is what many people use it for?"  
— Meghna Bal

When Nikhil Pahwa, the founder, editor of MediaNama and the host of the discussion, asked Parag Kar to distinguish SIM binding from device binding, Parag Kar answered by describing a test he had run about a year earlier on his ICICI Bank app. The sequence he described was:

- He kept the registered SIM in the phone and completed a transaction; the app worked.
    
- He blocked that SIM in software while the second SIM in his dual-SIM iPhone remained active; the app still worked.
    
- He removed the registered SIM and inserted an unrelated SIM; the app still worked.
    
- Only when he put the handset in airplane mode did it fail.
    

Parag Kar’s conclusion was that the app was bound to the device rather than to the SIM:

“So at the time when I tested this one year back, so it basically tells me that the app is bounded with the device, doesn't care which SIM it is, okay? Whether it is the original SIM, whether it is a new SIM, whether it is, it has to be there. It cannot be deactivated. You cannot put it in airplane mode. But if you take the SIM and put a different SIM on inside, it still works. So what do you call it? Device binding.”

He contrasted that with SIM binding, which in his definition would require the app to stop working if the registered SIM were removed and replaced with a new one. He also cautioned that he did not know whether ICICI Bank had changed its implementation since his test.

Responding to a participant’s observation that iOS historically did not expose SIM identifiers, whereas a newer Apple API returns only a yes/no answer about whether the registered number is present on the device, Kar agreed and explained:

“So what it does is actually, it gives a yes and no answer. … The OS will not give the permission to check the SIM, but it will respond using a yes or no answer. That's what it is going to do. That serves the purpose because you're not supposed to check the SIM. The OS is going to tell you that, yeah, that SIM with which you registered is still there in the device.”

In Kar’s reading, that kind of OS-level polling can establish presence, whether the registered SIM is still in the device, but it cannot establish whether the operator still regards the SIM as active. That distinction matters because, as argued by Suman Kar above.

4. When messaging apps become core channels of communications.

Referring to the Asia Center's research study that surveyed 2,033 consumers and 353 businesses between February and April 2026, Meghna Bal argued that messaging platforms serve as an important communication platform, especially for the users that are telecom independent. She said that one among the user group that could be impacted because of SIM binding is the student, international student group, who might continue to use WhatsApp accounts linked to Indian origin SIM. 

"....nearly 100% said that it would be inconvenient and burdensome, and it's an unacceptable risk in dangerous or emergency situations because losing internet access may mean that they cannot call services to help themselves or organize assistance or reach out to family." - Meghna Bal

Pahwa put the same case from his own use: a second handset kept on Wi-Fi, with data offloaded from the roaming phone, which would stop working under binding. Kar's answer was that a risk score would have to separate a genuine roamer from a borrowed identity, and that the operator has to be in the loop to do it. "If you don't involve the telecom operators, how will you say that that guy is actually roaming or not roaming?" he asked rhetorically.

A few business use cases that will be impacted because of SIM binding:

- One business number shared by several staff collapses into one phone: “A lot of businesses, what they do is they manage their customer communication through one number, right? Now, if you have one number, typically what a lot of businesses will do is even if there's like three or four people managing customer communications, everyone's kind of linked, logged into a session with that one number because you can't have like eight numbers across, you know, your customer communications,” argued Meghna Bal
    
- The Business API has no handset or SIM to check for: “In that instance, that entire API mechanism cannot work... you can't have a SIM for running, let's say, a call center responding to, let's say, 10, 15 things or even agents responding to people over this…. There's an exemption for API use and you immediately have a problem where the fraudsters will start using API for fraud.” argued Nikhil Pahwa
    
- CRM and API integrations fail alongside the number:  “It's not just agents. APIs and CRM, you know, interconnects are also going to fail because they're linked to WhatsApp. So, I mean, there's going to be a huge impact on business operations and people are going to not be able to meet their contracts, right? And I've not seen any discussion of that,” said Suman Kar
    
- Small owners lose the shop when they step away from the desktop: “Will this help the small business owners, right, who are using, you know, desktop-based WhatsApp apps to do transactions, business transactions when they are away using the same phone, right?”  Parag Kar  
    “I really do think this is going to tank large parts of, you know, different sectors, particularly D2C.” said Meghna Bal
    

A few more instances where SIM binding breaks real-world use cases

- In-flight Wi-Fi: “Many flights now have in-flight Wi-Fi, and it's particularly important on long-haul, on long-haul flights, to be able to stay in touch. You know, would that go away?” asked Meghna Bal.
    
- Lapsed prepaid recharge: “Most people, you have prepaid connections in India, and, you know, let's say recharges are not regular or frequent. Does that kind of block off their access if they're getting access to free Wi-Fi or they can't afford recharges?” asked Meghna Bal.
    
- Agents on servers: I'm running my agents on a remote server with, at times, my Telegram logged in. I might be sitting in Singapore, but my agent is operating out of a Raspberry Pi in Delhi. I know it's a small number, but there are people who are increasingly deploying personal agents on servers based in different parts of the world and logging into their messaging apps and that entire use case gets destroyed.” said Nikhil Pahwa. 
    
- Sigal-less areas that impact remote hotel businesses: “Signal is not universal in India, and universal service obligations, I do not think, have been served to the extent they should have been. So if that is the case, then why should consumers be punished, essentially, and businesses, for something that is very unclear in terms of its returns on mitigating fraud?”  Meghna Bal
    
- Offices that run from basements: “There are a lot of businesses that operate out of basements. So does this, again, create a problem for them? Because they, I mean, have no way to get in touch with the external world. The only way to contact me is to contact many lawyers who operate in basements, and it's impossible to get in touch with them outside of Wi-Fi and WhatsApp,” argued Meghna Bal
    

 “You are taking the Wi-Fi use case out. You are letting the phone to be running only on the telecom network [...] You are blocking the highway. You are creating pain on the users.” — Parag Kar

You can also watch the discussion online here: 

[https://www.youtube.com/watch?v=hF--L220kaM&t=7137s&pp=ygUJbWVkaWFuYW1h](https://www.youtube.com/watch?v=hF--L220kaM&t=7137s&pp=ygUJbWVkaWFuYW1h) 

Note: This discussion is being organised with support from Esya Centre.

Also read:

- [Exclusive: DoT clarifies 24-hour SIM binding checks for apps](https://www.medianama.com/2026/11/223-dot-clarifies-sim-binding-24-hour-checks/)
    
-  [True SIM Binding For Message Apps May Be Technically Infeasible: Experts](https://www.medianama.com/2025/12/223-sim-binding-message-apps-technically-infeasible-experts/)
    

**