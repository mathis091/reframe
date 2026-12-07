# **Secondary research: what non-users say**
*Step 1: Target dossier   |   Last update: 06/12/2026*
*Secondary data, collected **before** our own interviews. Used to build hypotheses and the interview guide, not as our persona.*

**Warning, before quoting in a deliverable:** open each URL and check the exact wording (quotes were extracted by a web tool). Reddit was not reachable by our tools: still to search manually.

## **1. Verbatims**

### **Older adults themselves** (Ray et al., USENIX Security 2021, 26 participants, 60+, avg age 70.4)
Source: [arXiv 2010.01973](https://ar5iv.labs.arxiv.org/html/2010.01973) / [USENIX](https://www.usenix.org/conference/usenixsecurity21/presentation/ray)

| # | Quote | Theme |
|---|---|---|
| 1 | "I don't think it [password manager] is as secure as keeping it in my good old address book." | Distrust / paper is enough |
| 2 | "It's simple. I always remember what a book is. And my book is safe. But you can take control of my phone." | Control |
| 3 | "Because I don't want to go into the cloud." | Distrust of the cloud |
| 4 | "Local storage is more secure because it adds a dimension of physical security that you can control." | Control |
| 5 | "What if your computer or something is down and all your passwords are stored and you can't retrieve 'em?" | Fear of losing access |
| 6 | "There can always be an error in the program or when you transfer to a new phone. It's only human." | Fear of losing access |
| 7 | "When you're on a fixed income, you're counting your pennies. And you gotta see what's important." | Price |
| 8 | "I'm not going to be making any more passwords now at my age." | No perceived need |
| 9 | "I would have to be convinced that it is really beneficial to me in some way." | No perceived need |

### **Their children, trying to help**
| # | Quote | Who | Theme | Source |
|---|---|---|---|---|
| 10 | "Set Mom up on 1Password a couple years ago, but it's just too hard. It was a mistake." | Son of an 84-year-old | Complexity, quit | [1Password community](https://www.1password.community/lounge-50/suggestions-for-helping-older-folks-get-used-to-1password-21009) |
| 11 | "I try to train her how to use it, then the next day she's completely forgotten how to use it." | Same | Complexity | same |
| 12 | "New plan is to go with a paper & pen notebook system." | Same | Back to paper | same |
| 13 | "it was an uphill battle getting my parents onboard with the idea of using a password manager." | 1Password community manager | Resistance | [1Password community](https://www.1password.community/1password-at-home-31/teaching-20-something-to-use-1password-22949) |
| 14 | "Yes i use a notebook as its better than any password manager." | Forum user, dad is 90 | Paper is enough | [MoneySavingExpert](https://forums.moneysavingexpert.com/discussion/6355399/best-password-manager-for-a-technophobe/p1) |
| 15 | "These have just been jotted down on bits of paper, notepads etc" | About a "technophobe" mother | Real practice | same |
| 16 | "She writes them in an address book but it still goes wrong somehow." | About an elderly mum | Real practice | [Mumsnet](https://www.mumsnet.com/talk/elderly_parents/4039925-Easy-password-manager-for-elderly-mum) |
| 17 | "She isn't tech savvy and doesn't always get the difference between username, password, passcode even email address!" | Same | Basic literacy | same |
| 18 | "I set my parents up with a notebook by the computer, but Google can save and auto fill passwords." | About her parents | Browser is enough | same |
| 19 | "She pulled out a small black book with scratch outs and the same password used multiple times." | About his mom | Real practice | [MacPowerUsers](https://talk.macpowerusers.com/t/getting-my-mom-to-use-a-password-manager/36507) |
| 20 | "every new app thrown into the mix just creates more complexity and is an issue." | About his mom | Complexity | same |
| 21 | "it's still very challenging getting the older generation to use password managers." | About family | Resistance | [Hacker News](https://news.ycombinator.com/item?id=23020183) |

### **France**
| # | Quote | Who | Theme | Source |
|---|---|---|---|---|
| 22 | « Les gens n'ont pas compris que le Cloud c'est l'ordinateur de quelqu'un d'autre » | UFC-Que Choisir forum, 2025 | Distrust of the cloud | [Que Choisir](https://forum.quechoisir.org/viewtopic.php?t=155225) |
| 23 | « je ne gère pas mes mots de passe sur smartphone, question de principe. » | UFC-Que Choisir forum, 2020 | Distrust | same |

## **2. Statistics**
| Figure | Source |
|---|---|
| 36% of US adults use a manager. Non-users: 37% not sure they need one, 23% distrust, 16% don't know how it works, 9% price, 9% too hard to set up | [Security.org 2024](https://www.security.org/digital-safety/password-manager-annual-report/) |
| 35% of 60+ memorize passwords vs 64% of under-30 | same |
| 63% of 65+ write passwords down at least often (vs 28% under 50); use of managers ≤ 25% at 50+ (unverified) (page blocked) | [Pew 2023](https://www.pewresearch.org/internet/2023/10/18/how-americans-protect-their-online-data/) |
| 55+: 37.4% don't use one for fear of hacking, 20.1% don't know what it is (unverified) | [PasswordManager.com × YouGov](https://passwordmanager.com/password-manager-trust-survey) |
| 42% of Boomers reuse passwords; manager use 46% Gen Z → 33% Gen X (6 countries incl. France) | [Bitwarden 2025](https://bitwarden.com/en-gb/resources/world-password-day) |
| 37% write passwords on paper; France = country where browser autofill is most popular | [Bitdefender 2024](https://www.bitdefender.com/fr-fr/blog/hotforsecurity/beaucoup-des-gens-ecrivent-encore-leurs-mots-de-passe-importants-sur-un-papier) |
| France: 8% use a manager, ~1 in 4 always use the same password | [CNIL / Médiamétrie 2018](https://cnil.fr/fr/5-arguments-pour-adopter-le-gestionnaire-de-mots-de-passe) |
| France: 69% reuse passwords, 10% use a manager, 28% write all passwords on a note | [IONOS / Bilendi 2019](https://www.phonandroid.com/?p=2247097) |

## **3. What it tells us (hypotheses to test in interviews)**
  - **H1: "My notebook works."** The real competitor is paper + memory + browser. Don't attack the notebook, start from it.
  - **H2: Control beats security.** They fear the cloud and losing access more than being hacked. Reassurance must be concrete (recovery plan, local option, trusted brand).
  - **H3: Adoption goes through a helper.** The adult child sets it up and does the support. **The buyer may be the child, the user the parent.** → Test in interviews: who decides, who pays?
  - **H4: Complexity kills retention.** Even when installed, they drop it (quote 10-12). Onboarding and human help matter more than features.
