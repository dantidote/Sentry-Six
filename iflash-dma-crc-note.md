# Inquiry: Ignoring DMA CRC for iPod 1st/2nd Generation Support

**To:** iFlash Support Team
**Subject:** Feature request — UDMA with CRC ignored for iPod 1st/2nd generation

---

Hi iFlash Team,

I know your adapters don't currently support the iPod 1st and 2nd generation,
and I understand why — those early models use an older ATA interface that
behaves differently from the later iPods you target. I wanted to raise a
specific technical request rather than a general compatibility question.

The sticking point for these first-generation iPods seems to be **DMA CRC
(Cyclic Redundancy Check) handling**. The early controllers don't negotiate or
tolerate CRC the way later devices do, which causes the drive to fail
detection or behave unreliably.

To be clear about what I'm asking for: I'm **not** looking to fall back to PIO.
I'd like to keep full **UDMA** transfer speeds, but have the adapter **ignore
(disable) the CRC** so the early iPod controller will accept it. UDMA with CRC
checking simply bypassed/disabled, rather than dropping down to a slower legacy
mode.

The **iSphynxII** project documents this exact problem and how the 1st/2nd gen
ATA interface handles (and chokes on) CRC during DMA transfers — it's the best
reference I've found for the behavior, and it may be useful background for
whoever on your team looks at this.

So my questions are:

1. Is it possible — via firmware, a jumper/solder pad, or a config tool — to
   run your adapter in **UDMA mode with CRC ignored/disabled**?

2. If not currently possible, is it something that could be added in a firmware
   update or future hardware revision? There's a small but dedicated community
   restoring these first-gen iPods that would benefit.

3. Are there any **known-good card models or capacities** that you'd suggest we
   start testing with for this use case?

I'm happy to test on real 1st/2nd gen hardware and report results back if that
would help. Thanks very much for considering it — your adapters have kept a lot
of classic hardware alive, and 1st/2nd gen support would close one of the last
gaps.

Best regards,
[Your name]
[Your contact details / order number, if relevant]
