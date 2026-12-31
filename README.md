<p><img src="assets/banner.svg" alt="Salinthip Keereerat. IoT networks, reliable routing, simulation. College of Computing, Prince of Songkla University, Phuket Campus, Thailand. Animation: one duck takes a safe route across a network and gets home, another swims into a risky relay and disappears." width="100%"></p>

<p align="center"><em>My thesis in one picture: each duck is a data packet. The one that steers around the unreliable relays (orange) gets home.</em></p>

## About me

I am Salinthip. My thesis research is in computer networks, at the College of Computing, Prince of Songkla University, Phuket Campus. I simulate wireless sensor networks to find out where they lose data and how better routing can prevent it.

I am applying for a master's degree, where I want to keep working on dependable IoT networks. Alongside research, I have worked on applied cryptography and web development, including a live website for a local business.

**Research interests:** IoT and wireless mesh networks, reliable routing, network simulation, reproducible experiments

## Thesis: keeping IoT networks reliable

**[Analysis of Gateway-Centric IoT Wireless Mesh Networks Using NS-3](https://github.com/SalinCalyna/-iot-network-performance-ns3)**

**The problem.** In many IoT systems, every sensor sends its data to one gateway by passing it through other sensors. A few unreliable relays can break the whole network.

**What I did.** I used the ns-3 simulator to compare routing methods on Wi-Fi 6 networks, giving each method the same sensor positions, traffic and unreliable relays.

**What I found.** Risk-aware routing, which steers around unreliable relays, kept delivering almost every packet while static routing lost nearly a quarter.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/delivery-dark.svg">
  <img src="assets/delivery-light.svg" alt="Line chart. With three high-risk relays, risk-aware routing delivers 99.5% of packets and static routing delivers 76.3%." width="100%">
</picture>
</p>

- With three high-risk relays, the gain over static routing was **23.18 percentage points** (95% CI 19.81 to 26.54). The standard protocols OLSR and AODV delivered 93.9% and 94.5%.
- The cost was small: 95th-percentile delay rose by 4.1 to 9.1 ms.
- This is a best case, because the simulated router knows exactly which relays are risky.
- In a separate IEEE 802.11b study, I traced most of the unexplained packet loss to a simulation artifact in address resolution (ARP), then re-ran the core experiments without it.

**[Open the interactive dashboard](https://salincalyna.github.io/-iot-network-performance-ns3/site/index.html)** or read the [methodology](https://github.com/SalinCalyna/-iot-network-performance-ns3#methodology) and [limitations](https://github.com/SalinCalyna/-iot-network-performance-ns3#limitations).

## Other projects

### [Chairoj Used Car](https://github.com/chairojusecar/chairojusecar.github.io)

A live website I built for a used car and motorcycle shop in Songkhla, Thailand. Customers can browse the cars in stock, estimate loan payments, read buying and registration guides, and message the shop. It works in Thai, English, Chinese and Malay, in both Latin and Jawi script. The shop's details and car listings are edited in a single file, and a script generates a searchable page for each car. [Visit the website](https://chairojusecar.github.io/).

`JavaScript` `HTML` `CSS` `Node.js` `GitHub Pages`

### [Computer Security Labs](https://github.com/SalinCalyna/Com-Security)

Python solutions to cryptography challenges, from classical ciphers to modern ones. They include breaking a reused one-time pad, detecting repeated blocks in AES-ECB, a meet-in-the-middle attack on double DES, and message authentication with HMAC and AES-GCM.

`Python` `PyCryptodome` `pwntools`

### [Meo Tailtreats](https://github.com/SalinCalyna/meo-tailtreats)

An online pet shop with product search, a shopping cart, an admin page for managing products, and user accounts with hashed passwords.

`Next.js` `TypeScript` `Prisma` `SQLite` `Tailwind CSS`

### [Salina Tarot](https://github.com/SalinCalyna/Salina-Tarot)

An illustrated tarot web app in Thai, French and Turkish, with a 78-card deck, a daily card and a saved reading history. [Try it in your browser](https://salincalyna.github.io/Salina-Tarot/).

`JavaScript` `HTML` `CSS` `SVG`

## Skills

| Area | Tools and methods |
|---|---|
| Network simulation | ns-3, C++, Wi-Fi 6, IEEE 802.11b, AODV, OLSR |
| Data analysis | Python, pandas, Matplotlib, paired comparisons, confidence intervals |
| Security | Block ciphers, hashing, message authentication |
| Web development | TypeScript, JavaScript, Next.js, Flask, Prisma |
