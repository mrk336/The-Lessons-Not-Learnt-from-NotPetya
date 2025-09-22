# The-Lessons-Not-Learnt-from-NotPetya

*By:Mark Mallia*

By any measure, NotPetya was a watershed moment in cybersecurity. It was the kind of attack that forced CISOs and anyone in the IT/Cybersecurity space to rethink everything from patching cycles, geopolitical risk,Ai risk and supply chain modeling. Yet here we are, eight years later, watching the aviation industry reel from a wave of breaches that feel eerily familiar. The question isn’t just what went wrong. It’s why the industry keeps repeating the same mistakes.

**NotPetya: The Wake-Up Call That Didn’t Wake Us Up**

In June 2017, a malicious worm disguised as ransomware tore through Ukrainian systems before cascading across the globe. NotPetya exploited a compromised update mechanism in M.E.Doc, a widely used Ukrainian tax software. Once inside, it used EternalBlue and Mimikatz to propagate laterally, encrypting master boot records and rendering machines inoperable. Companies like Maersk, Merck, and FedEx suffered hundreds of millions in damages. The attack was later attributed to Russian state actors, with the intent not to extort but to destroy.

The industry responded with urgency. Boards demanded answers. CISOs scrambled to implement segmentation, offline backups, and stricter patching protocols. But beneath the surface, many organizations quietly resumed business as usual.

**2025: Airlines Under Siege**

Fast forward to today. Airlines across continents Qantas, Air France KLM, WestJet, and Malaysia’s KLIA have been hit by a coordinated wave of breaches. This time, the attackers aren’t nation-states but sophisticated cybercriminals, likely linked to groups like Scattered Spider. Their weapon of choice isn’t a worm but a blend of social engineering, phishing, and exploitation of third-party customer service platforms.

The goal isn’t destruction. It’s data. Millions of passenger records, loyalty points, and travel itineraries have been exposed. The attackers are monetizing stolen credentials, selling access, and demanding ransoms. The impact is less visible than NotPetya’s scorched-earth tactics but no less dangerous.

**Comparing the Two: Different Motives, Same Blind Spots**

NotPetya and the airline hacks differ in intent and execution. One was a geopolitical cyberweapon; the other is a financially motivated crime spree. But the underlying vulnerabilities are strikingly similar.

Both exploited third-party platforms with weak security controls. Both relied on lateral movement once inside. And both revealed a troubling truth: many organizations still lack visibility into their digital supply chains.

The response, too, has been uneven. After NotPetya, Maersk famously rebuilt its entire IT infrastructure from a single surviving domain controller. In contrast, airlines have issued breach notifications and cut off attackers but few have undertaken systemic overhauls.

**What We Should Have Learned—and Still Can**

1. **Third-Party Risk Isn’t Optional**  
   The weakest link is often outside your perimeter. Vendor assessments must go beyond checkboxes. Continuous monitoring, contractual security obligations, and shared incident response plans are non-negotiable.

2. **Segmentation Saves Lives**  
   Flat networks are an invitation to disaster. Microsegmentation, identity-aware access controls, and zero trust architectures should be standard, not aspirational.

3. **Backups Must Be Immutable and Isolated**  
   NotPetya taught us that backups are useless if they’re compromised. Immutable storage and offline replication are critical. This is why tape drives and M-Disks still have a place in my arsenal and they are not going out of the door anytime soon. 

4. **Security Culture Starts at the Help Desk**  
   Social engineering remains the most effective attack vector. Training, playbooks, and escalation protocols must be embedded at every level—especially in customer-facing teams.

5. **Incident Response Needs Muscle Memory**  
   Tabletop exercises aren’t just for compliance. They build reflexes. The difference between chaos and containment often comes down to preparation.

**Final Thoughts**

NotPetya wasn’t just a wake-up call it was a siren. Yet here we are, years later, still patching symptoms instead of fixing root causes. Cybersecurity isn’t a quarterly initiative or a compliance checkbox. It’s a discipline built on muscle memory, shared accountability, and relentless foresight. The airline breaches of 2025 didn’t happen in a vacuum they happened because we forgot. **Again**.

If we continue to treat lessons as temporary reactions instead of permanent shifts, the next breach won’t surprise us. It’ll shame us.
