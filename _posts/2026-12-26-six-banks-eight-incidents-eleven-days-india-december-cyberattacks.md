---
title: "Six Banks, Eight Incidents, Eleven Days: India’s December of Cyberattacks"
description: "Six Indian banks disclosed eight cyber incidents between 14 and 24 December 2026. What happened at each, the ₹92.5 crore MahaPay fraud, common themes, and lessons for defenders."
date: 2026-12-26 09:00:00 +0000
categories: [OSINT]
tags: [osint, threat-intel, banking, india, incident-analysis]
redirect_from: /blog/india-december-2026-bank-cyberattacks/
---

Between 14 and 24 December 2026, six Indian banks told regulators or the public about eight separate cyber incidents. Only two confirmed that money was taken: Bank of Maharashtra lost about ₹92.5 crore, and CSB Bank found unauthorised transactions it has not yet quantified.

The rest ranged from bot traffic and attempted break-ins to suspected stolen customer logins. Several banks switched off online transfers to contain them. Nothing published so far links the incidents to one attacker or campaign.

## Bank by bank

Eight disclosures from six banks, newest first. Bank of India reported three separate incidents in six days.

| Disclosed | Bank | What happened | Money lost |
| --- | --- | --- | --- |
| 24 Dec | [Bank of India](https://news.sulat.com/2026/12/25/bank-of-india-cyber-attack/) (India) | Incident in the transaction flow of its Universal Application; some customers’ logins suspected compromised. Fund transfers and new payees suspended across retail, mobile and corporate banking. | Not stated |
| 24 Dec | [CSB Bank](https://bsc.news/news/csb-bank-cyber-incident-unauthorized-transactions) | Unauthorised transactions in certain customer accounts, suspected to come from a cyber incident. Some digital services paused, then restored. | Not stated |
| 23 Dec | [Indian Bank](https://collegesimplified.in/blogs/multiple-indian-banks-face-cybersecurity-incidents-in-december-2026-what-customers-need-to-know) | Internet banking suspended after bot traffic from Indian and overseas IP addresses; restored on 23 December. The IndSMART app kept working. | None reported |
| 22 Dec | [Punjab & Sind Bank](https://www.outlookmoney.com/news/punjab-sind-bank-detects-attempted-cyber-security-incident-discloses-details-to-stock-exchanges) | An attempted incident; nature not disclosed. Online banking briefly halted. | None found |
| 21 Dec | [Bank of India](https://news.sulat.com/2026/12/25/bank-of-india-cyber-attack/) (Uganda) | Mobile banking at its Ugandan subsidiary suspended while logs were reviewed. | Not stated |
| 19 Dec | [Bank of India](https://global1.news/bank-of-maharashtra-bank-of-india-cyber-incidents-no-details) (Kenya) | Attempted unauthorised access to its Kenyan mobile app, which runs on a third party’s cloud. | Not stated |
| 19 Dec | [Bank of Maharashtra](https://www.businesstoday.in/india/story/bank-of-maharashtra-cyber-fraud-6-detained-rs15-crore-frozen-pune-police-probe-1100-accounts-574995-2026-12-22) | Fraudulent transfers out of corporate accounts through its MahaPay platform, 14–17 December. | About ₹92.5 crore |
| 14 Dec | [Kotak Mahindra Bank](https://playciso.com/blog/indian-banks-cyber-incidents-december-2026) | Suspicious activity in parts of its cloud infrastructure. Net banking, mobile banking and UPI paused, then restored. | None found |

Bank of Baroda also made headlines over a claimed 5TB data leak, but it is [not in the count](#why-bank-of-baroda-isnt-in-the-count-25-december) because the bank denies a new breach.

SBI Life Insurance isn’t counted either, as it is an insurer, not a bank. On 24 December it [reported a suspected security event](https://www.newindianexpress.com/business/2026/Dec/24/boi-temporarily-halts-digital-fund-transfers-after-cyber-incident-sbi-life-reports-security-event) on an internet-facing application after unusually high traffic from a few IP addresses. It [blocked them](https://www.business-standard.com/companies/news/boi-halts-fund-transfers-after-cyber-scare-sbi-life-flags-security-event-126122500091_1.html) and said it had seen no other suspicious activity.

## The other five banks, one by one

### Kotak Mahindra Bank: suspicious activity in the cloud (14 December)

Kotak was the first to disclose, on 14 December. It found suspicious activity in parts of its cloud infrastructure and paused net banking, mobile banking and UPI as a precaution. Services were restored later; the bank has not said how long they were down.

Kotak said it had found no customer data compromise or financial loss so far. It gave no technical detail about what the suspicious activity was or how it was spotted.

### Bank of India: three incidents in six days (19, 21 and 24 December)

Bank of India is the only lender with more than one incident this month, and the incidents moved from its overseas units to its home market.

1. **Kenya, 19 December:** an attempt to get unauthorised access to its Kenyan mobile banking app. That app runs on a third party’s cloud platform, separate from the bank’s own systems.
2. **Uganda, 21 December:** mobile banking at its Ugandan subsidiary was suspended while the bank reviewed its logs.
3. **India, 24 December:** the bank detected an attempted attack on the transaction flow of its Universal Application, and suspects some customers’ login details were compromised.

The Indian incident is the largest disruption of the month. The bank stopped fund transfers and adding new payees across retail internet banking, mobile banking and corporate internet banking. Its Omni Retail and Omni Biz internet banking went offline, the Omni Neo app switched to view-only, and QR payments were suspended. No date has been given for a full return.

Bank of India says it has protected the affected customers and started a detailed assessment, with no material impact on domestic operations. It has not said how many customers are affected or whether any money left their accounts.

### Punjab & Sind Bank: an attempt, no loss (22 December)

Punjab & Sind Bank told the BSE and NSE on 22 December that it had detected an attempted cyber security incident. It did not say what kind of attack it was or which systems were targeted.

Its first assessment found no financial loss to the bank or its customers. Online banking was briefly halted, and the bank does not expect its operations or business continuity to be affected.

### Indian Bank: four days without internet banking (restored 23 December)

Indian Bank’s retail and corporate internet banking was down for about four days, affecting a platform with around 1.2 crore users. It came back in the early hours of 23 December.

In a statement reported by IANS, the bank said it had seen a huge volume of malicious traffic from IP addresses in India and abroad, through bot-based attacks on its internet banking platform. It suspended the service as a precaution against fraud, ran security scans and strengthened its defences before restoring it. Its IndSMART mobile app, used by about 2.8 crore customers, kept working throughout.

The bank’s messaging was not consistent. During the outage it told customers the service was down for urgent maintenance, and some outlets report that it described the disruption as precautionary maintenance rather than a confirmed attack. No loss or data breach has been reported.

### CSB Bank: unauthorised transactions (24 December)

CSB Bank, based in Kerala, is the only lender besides Bank of Maharashtra to confirm money moving without permission. Its stock exchange filing on 24 December said it had found unauthorised transactions in certain customer accounts, which it suspects came from a cyber incident.

The bank paused some digital banking services and has since restored them. It says it has protected the affected customers and that the incident had no material impact on the bank or its finances. It has not said how many accounts were hit, how much money was involved, or whether customers have been refunded.

### Why Bank of Baroda isn’t in the count (25 December)
{: #why-bank-of-baroda-isnt-in-the-count-25-december}

Several lists of December’s bank attacks include Bank of Baroda. This post doesn’t count it, because the bank denies a new breach.

A hacker using the name “Mr_Racoon” [claimed on a breach forum](https://www.bhaskarenglish.in/business/news/bank-baroda-bank-india-cyberattack-data-leak-sbi-security-breach-140093933.html) to have about 5TB of customer data, including account-opening forms, identity photos and loan documents. The claim [has not been independently verified](https://news.abplive.com/business/bank-of-baroda-data-leak-hacker-claims-5tb-customer-data-stolen-1881672).

On 25 December the bank [told the stock exchanges](https://legal.economictimes.indiatimes.com/news/corporate-business/bank-of-baroda-says-no-fresh-data-leak-links-reports-to-july-2026-incident/137053118) there was no evidence of a fresh incident, and linked the reports to July 2026. Back then, [a stolen login session for an employee’s email account](https://www.livemint.com/market/stock-market-news/banking-cyber-attack-bank-of-maharashtra-indian-bank-csb-bank-of-india-stocks-to-watch-when-market-opens-on-monday-11798197675883.html) gave attackers access to some SharePoint files, which were later published on the dark web.

## The big one: Bank of Maharashtra and MahaPay

Attackers moved about ₹92.5 crore out of three institutional accounts at Bank of Maharashtra between 14 and 17 December. The bank detected the breach on 17 December, the last day of the transfers.

The target was MahaPay, the bank’s payment platform for corporate clients. Pune Police have described the attack in stages:

1. **Access:** hackers got into the MahaPay server.
2. **OTP system:** the Police Commissioner said the attackers breached the network and compromised the one-time-password system.
3. **Approval controls:** investigators suspect the attackers altered admin permissions and tampered with the maker-checker process, where one person starts a payment and another approves it. That let them push bulk transfers.
4. **Layering:** the money was spread across about 1,100 beneficiary accounts. Police say ₹54–57 crore of it, depending on the report, went into [just 19 accounts](https://mymaharashtra.in/en/gunhe/bank-of-maharashtra-cyber-attack-92-crore-frozen-six-detained-pune-police-11175) or [19 transactions of over ₹1 crore each](https://www.hindustantimes.com/cities/pune-news/six-more-detained-71-390-bank-accounts-under-scanner-101797965678697.html).

The biggest loss, [₹86.14 crore according to the state and about ₹88 crore according to police](https://www.thetechbag.com/blog/bank-of-maharashtra-92-crore-theft-mahapay-1113-transfers), came from an account of the Chief Minister Gram Sadak Yojana, Maharashtra’s rural-roads scheme. BCCI says [₹3.92 crore was debited from its account](https://www.ndtv.com/business-news/bank-of-maharashtra-cyber-fraud-entire-rs-92-5-crore-stolen-restored-no-loss-to-state-bcci-12493412) and has since been reversed; police had put the figure at about ₹3.5 crore. A third client, Sumeet Facilities, has been named in later reports. Police say no retail customer lost money.

As of 21 December, police had detained six people and frozen about ₹14–15 crore, but made no formal arrests. Later reports [put the detentions at 12](https://www.hindustantimes.com/cities/pune-news/six-more-detained-71-390-bank-accounts-under-scanner-101797965678697.html) by 22 December, and say the bank has [credited the full amount back](https://www.ndtv.com/business-news/bank-of-maharashtra-cyber-fraud-entire-rs-92-5-crore-stolen-restored-no-loss-to-state-bcci-12493412) to the affected accounts. That is not the same as recovering the stolen money: the bank [repaid the accounts from its own funds](https://www.hindustantimes.com/cities/mumbai-news/6-detained-over-bank-of-maharashtra-fraud-101797880110493.html), Hindustan Times reports, and police are still tracing what was taken. The money went out in [1,113 transactions to accounts at 57 banks](https://www.ndtv.com/business-news/bank-of-maharashtra-cyber-fraud-entire-rs-92-5-crore-stolen-restored-no-loss-to-state-bcci-12493412). The case was registered at Pune City Cyber Police on a complaint from the bank’s IT Chief General Manager. How the attackers first got in has not been disclosed.

## Patterns across the incidents

The December incidents share some common themes in what was targeted and when. Nothing yet shows they are the work of one attacker.

1. **The money-movement controls were the target.** Bank of Maharashtra’s attackers tampered with the maker-checker approval step and the OTP system. Bank of India’s first move was to stop fund transfers and new payees. CSB Bank found unauthorised transactions.
2. **It matches what CERT-In warned about.** On 9 October, [CERT-In warned](https://www.cert-in.org.in/s2cMainServlet?pageid=PUBVLNOTES02&VLCODE=CIAD-2026-0046) that attackers were abusing payment and disbursement APIs at NBFCs, digital lenders, fintechs, payment service providers and wallet operators. Its [4 November update (CIAD-2026-0058)](https://www.cert-in.org.in/s2cMainServlet?pageid=PUBVLNOTES02&VLCODE=CIAD-2026-0058) said the campaign was still active. A [20 November advisory](https://www.moneylife.in/article/certin-warns-of-payment-fraud-and-aidriven-cyberattacks-in-india/82243.html) described attackers altering business records or approval relationships, so that legitimate approval processes push the money out. That is close to the police account of Bank of Maharashtra. The same advisory said the fraud had spread to providers supporting government-linked payments; Bank of Maharashtra’s biggest loss came from a government scheme account.
3. **One tight cluster before the holidays.** All six banks disclosed between 14 and 24 December, and Bank of India’s domestic incident landed on Christmas Eve. CERT-In had [flagged that attackers time strikes for weekends and holidays](https://www.moneylife.in/article/crafty-falcon-cyber-threat-escalates-as-aidriven-attacks-target-banks-fintechs-and-nbfcs/82128.html).
4. **Internet-facing channels, where disclosed.** Where banks named the affected systems, they were corporate payment portals, internet banking, mobile apps or the cloud. Punjab & Sind Bank did not say which systems were targeted, and CSB Bank’s entry point has not been made public. CERT-In also [warned of entry through internet-facing test and staging systems](https://www.moneylife.in/article/crafty-falcon-cyber-threat-escalates-as-aidriven-attacks-target-banks-fintechs-and-nbfcs/82128.html), and of shared or hardcoded credentials.
5. **Noisy attacks and quiet fraud.** Indian Bank’s bot traffic and Punjab & Sind Bank’s attempt caused disruption without loss. Bank of Maharashtra and CSB Bank lost money with little warning. Noise is sometimes used to distract defenders, but nothing shows that happened here.
6. **Mostly public-sector banks.** Four of the six lenders are public sector: Bank of Maharashtra, Bank of India, Punjab & Sind Bank and Indian Bank.
7. **Bank of India moved from overseas to India.** Its incidents went from Kenya to Uganda to India in six days. That could be one attacker probing inward, but the bank has not linked them.
8. **The same response playbook.** Banks switched off digital services, filed brief disclosures saying “no material impact”, and gave few details. Most of what is public came from the police.

Three cautions apply. No attacker has been identified for any incident, and CERT-In has not tied its named threat actor, “Crafty Falcon”, to any of them. The methods differ: bot traffic, stolen logins and approval-control tampering. And once Bank of Maharashtra went public on 19 December, other banks may have disclosed smaller incidents they would otherwise have kept quiet, which can make a month look more coordinated than it was.

The timing also matters for defenders. Microsoft patched [NemesIIS (CVE-2026-142748)](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html), a critical flaw in IIS and ASP.NET, on 8 December. [Exploitation attempts began within hours of public disclosure](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html) and grew into mass attacks. No bank has said any of these incidents used it, but it shows how small the window between disclosure and exploitation now is.

## Lessons for banks and security teams

Most of these lessons need no forensic report to act on. They follow from what is already public.

1. **Keep a live asset inventory.** Every server and application, with its tech stack and owner. When a critical CVE lands, you should know in minutes which systems run the affected software, without waiting for a scanner plugin.
2. **Agree emergency patching in advance.** A fast-track path for actively exploited flaws, so a critical fix doesn’t wait on a meeting. Anything exposed since exploitation began needs a compromise check, not just a patch.
3. **Alert on control changes.** A change to admin roles or to maker-checker settings on a payment platform should page someone within minutes.
4. **Watch the money, not just the network.** Velocity alerts on institutional accounts, and flags when payments fan out to hundreds of new beneficiaries.
5. **Treat the OTP stack as a crown jewel.** Bind each OTP to its amount and payee, verify it only on the server, and keep the OTP service unreachable from internet-facing servers.
6. **Test the business logic, not just the scanner.** Penetration tests should try to skip the OTP step, approve your own payment, change account IDs in API calls and push bulk batches.
7. **Rehearse reporting.** Banks must report incidents to CERT-In and RBI within six hours of detection. Practise it before it happens.

## What customers should do

If you bank with any of these lenders, a few habits cut your risk, whatever caused the incidents.

- **Check your statements** for transactions you don’t recognise, and report them to your bank straight away.
- **Change your internet banking password** if your bank has said logins may be compromised, as Bank of India has.
- **Never share an OTP, PIN or password** with anyone, including callers who say they are from your bank.
- **Expect scams that use the news.** Fraudsters will send “your account is affected” messages with fake links. Use only your bank’s official app or website.
- **Report fraud fast:** call the national cybercrime helpline, 1930, or file at cybercrime.gov.in. Speed improves the chance of freezing the money.

## Sources

- [Business Today: 6 detained, ₹15 crore frozen](https://www.businesstoday.in/india/story/bank-of-maharashtra-cyber-fraud-6-detained-rs15-crore-frozen-pune-police-probe-1100-accounts-574995-2026-12-22)
- [Deccan Herald: six detained, ₹14–15 crore frozen](https://www.deccanherald.com/india/maharashtra/rs-92-crore-bom-fraud-six-persons-detained-rs-14-15-crore-frozen-multi-agency-probe-on-4262217)
- [My Maharashtra: ₹57 crore went into 19 accounts](https://mymaharashtra.in/en/gunhe/bank-of-maharashtra-cyber-attack-92-crore-frozen-six-detained-pune-police-11175)
- [Punekar News: Addl CP Tejasvi Satpute on maker-checker tampering](https://www.instagram.com/reel/DhLCEHGhlzy/)
- [IBTimes India: network breach and OTP compromise](https://www.ibtimes.co.in/bank-maharashtra-cyber-attack-rs-92-5-crore-fraud-bcci-maharashtra-government-accounts-hacked-909293)
- [Oneindia: access to the MahaPay server](https://www.oneindia.com/mumbai/92-5-crore-bank-fraud-bcci-maharashtra-government-accounts-targeted-in-mahapay-cyberattack-8294665.html)
- [Sulat: Bank of India suspends online transfers](https://news.sulat.com/2026/12/25/bank-of-india-cyber-attack/)
- [BSC News: CSB Bank cyber incident](https://bsc.news/news/csb-bank-cyber-incident-unauthorized-transactions)
- [Outlook Money: Punjab & Sind Bank attempted incident](https://www.outlookmoney.com/news/punjab-sind-bank-detects-attempted-cyber-security-incident-discloses-details-to-stock-exchanges)
- [College Simplified: December incidents, including Indian Bank](https://collegesimplified.in/blogs/multiple-indian-banks-face-cybersecurity-incidents-in-december-2026-what-customers-need-to-know)
- [PlayCISO: Kotak Mahindra and five banks compared](https://playciso.com/blog/indian-banks-cyber-incidents-december-2026)
- [The Logical Indian: Bank of Baroda clarification](https://thelogicalindian.com/fresh-cyberattacks-target-banks-138599/)
- [ET LegalWorld: Bank of Baroda says no fresh data leak](https://legal.economictimes.indiatimes.com/news/corporate-business/bank-of-baroda-says-no-fresh-data-leak-links-reports-to-july-2026-incident/137053118)
- [Bhaskar English: the 5TB Bank of Baroda claim](https://www.bhaskarenglish.in/business/news/bank-baroda-bank-india-cyberattack-data-leak-sbi-security-breach-140093933.html)
- [ABP Live: Bank of Baroda claim not verified](https://news.abplive.com/business/bank-of-baroda-data-leak-hacker-claims-5tb-customer-data-stolen-1881672)
- [Mint: Bank of Baroda’s July 2026 disclosure](https://www.livemint.com/market/stock-market-news/banking-cyber-attack-bank-of-maharashtra-indian-bank-csb-bank-of-india-stocks-to-watch-when-market-opens-on-monday-11798197675883.html)
- [The New Indian Express: SBI Life reports a suspected security event](https://www.newindianexpress.com/business/2026/Dec/24/boi-temporarily-halts-digital-fund-transfers-after-cyber-incident-sbi-life-reports-security-event)
- [Business Standard: SBI Life blocks suspicious IP addresses](https://www.business-standard.com/companies/news/boi-halts-fund-transfers-after-cyber-scare-sbi-life-flags-security-event-126122500091_1.html)
- [The Hacker News: NemesIIS exploited within hours of disclosure](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html)
- [The Hacker News: NemesIIS under mass exploitation](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html)

* [Siasat: Bank of India suspends Omni banking and QR payments](https://www.siasat.com/bank-of-india-suspends-digital-services-over-cyberattack-threats-3607512/amp/)
* [Digit: Bank of India and CSB Bank incidents](https://www.digit.in/news/general/bank-of-india-and-csb-bank-report-cyber-incidents-temporarily-suspend-some-digital-banking-services-check-details.html)
* [Free Press Journal: Indian Bank restores internet banking after bot attacks](https://freepressjournal.in/tech/indian-bank-restores-internet-banking-services-after-bot-based-cyberattack-forces-temporary-suspension)
* [VARINDIA: Indian Bank’s four-day disruption](https://www.varindia.com/news/Bot-Attacks-on-Indian-Bank-Expose-India%E2%80%99s-Banking-Cyber-Vulnerabilities)
* [RMA India: Indian Bank’s maintenance explanation](https://rmaindia.org/indian-bank-denies-cyberattack-attributes-service-disruption-to-security-maintenance/)

- [Hindustan Times: six more detained, taking the total to 12](https://www.hindustantimes.com/cities/pune-news/six-more-detained-71-390-bank-accounts-under-scanner-101797965678697.html)
- [NDTV: full ₹92.5 crore restored; 1,113 transactions across 57 banks](https://www.ndtv.com/business-news/bank-of-maharashtra-cyber-fraud-entire-rs-92-5-crore-stolen-restored-no-loss-to-state-bcci-12493412)
- [Hindustan Times: bank repaid the three accounts from its own funds](https://www.hindustantimes.com/cities/mumbai-news/6-detained-over-bank-of-maharashtra-fraud-101797880110493.html)
- [TechBag: amounts by client, and why “credited back” is not “recovered”](https://www.thetechbag.com/blog/bank-of-maharashtra-92-crore-theft-mahapay-1113-transfers)
- [Global1: Bank of Maharashtra and Bank of India incidents](https://global1.news/bank-of-maharashtra-bank-of-india-cyber-incidents-no-details)
- [CERT-In: advisory CIAD-2026-0046, 9 October 2026](https://www.cert-in.org.in/s2cMainServlet?pageid=PUBVLNOTES02&VLCODE=CIAD-2026-0046)
- [CERT-In: advisory CIAD-2026-0058, 4 November 2026](https://www.cert-in.org.in/s2cMainServlet?pageid=PUBVLNOTES02&VLCODE=CIAD-2026-0058)
- [Moneylife: CERT-In’s Crafty Falcon advisory](https://www.moneylife.in/article/crafty-falcon-cyber-threat-escalates-as-aidriven-attacks-target-banks-fintechs-and-nbfcs/82128.html)
- [Moneylife: CERT-In’s 20 November advisory](https://www.moneylife.in/article/certin-warns-of-payment-fraud-and-aidriven-cyberattacks-in-india/82243.html)
- [Delta Phi: CERT-In advisories of October and November 2026](https://deltaphi.in/blog/phishing-attacks-indian-banks-december-2026/)
- [The Terminal: CERT-In’s Crafty Falcon advisory and what banks disclosed](https://theterminal.space/security/india-cyber-incidents-imd-punjab-sind-bank-december-2026)
