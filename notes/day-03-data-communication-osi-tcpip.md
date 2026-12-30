# Day 03 — Data Communication: OSI vs TCP/IP Model

> BCA 3rd Sem — Data Communications (BCA-322) ke liye simple Hinglish note.
> Exam mein English mein likhna hai, isliye neeche ready-to-write points bhi diye hain.

## Pehle simple samjho

Jab hum phone se kisi ko message bhejte hain, data seedha nahi jata.
Data chhote-chhote steps se guzarta hai — jaise ek parcel pehle pack hota hai,
phir address lagta hai, phir truck se jata hai, aur dusri taraf ulta order mein khulta hai.

**OSI Model** aur **TCP/IP Model** yahi steps batate hain ki data ek computer
se dusre computer tak kaise travel karta hai.

## OSI Model — 7 Layers

Neeche se upar yaad karo: **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way

| Layer | Naam | Kaam (simple) |
|-------|------|---------------|
| 7 | Application | User ke saamne wali app — browser, email |
| 6 | Presentation | Data ka format, encryption, compression |
| 5 | Session | Connection shuru/band karna, dialogue control |
| 4 | Transport | Data sahi-salmat pahunche (TCP/UDP), port number |
| 3 | Network | Raasta chunna — IP address, routing |
| 2 | Data Link | Ek hop se dusre hop tak — MAC address, frame |
| 1 | Physical | Asli wire/signal — bits (0 aur 1) bhejna |

## TCP/IP Model — 4 Layers

Internet asal mein TCP/IP par chalta hai. Isme sirf 4 layers hain:

| Layer | OSI se match | Example |
|-------|--------------|---------|
| Application | OSI 5+6+7 mila ke | HTTP, FTP, SMTP, DNS |
| Transport | OSI 4 | TCP, UDP |
| Internet | OSI 3 | IP, ICMP |
| Network Access | OSI 1+2 mila ke | Ethernet, Wi-Fi |

## Exam mein likhne wale points (English)

- OSI is a **reference model** with 7 layers, developed by ISO. It is mainly
  used for understanding and teaching.
- TCP/IP is a **practical model** with 4 layers, used in the real Internet.
- In OSI, the Transport layer guarantees delivery; in TCP/IP, TCP does this job.
- OSI separates Presentation and Session layers, while TCP/IP merges them
  into the Application layer.
- OSI is protocol-independent; TCP/IP is built around specific protocols
  (TCP, IP, UDP).

## Ek line mein yaad rakho

**OSI = theory samajhne ke liye (7 layers), TCP/IP = asal internet chalane ke liye (4 layers).**

## Kal ka plan

- Data Communication: Transmission media (guided vs unguided) ke notes.
