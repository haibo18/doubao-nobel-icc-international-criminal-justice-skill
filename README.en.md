# The International Criminal Court (ICC) and Permanent International Criminal Accountability: The Rome Statute System, Jurisdiction over Four Core Crimes and Ending Impunity

- Date: 2026-12-07 16:08 (Asia/Shanghai)
- Field: Peace
- Status: Open — formal statement, NOT proved

## Background

A permanent international criminal court has long been a goal of the international community. Building on the Nuremberg and Tokyo trials in the 20th century, definitions of genocide, crimes against humanity and war crimes took shape; after the Cold War, the International Criminal Tribunal for the former Yugoslavia (ICTY) and the International Criminal Tribunal for Rwanda (ICTR) were established as ad hoc tribunals, but they addressed crimes only in a specific time frame and specific conflicts. This produced a consensus that an independent, permanent criminal court was needed.

The legal process to establish the permanent court stretched over decades. In 1948 the UN General Assembly asked the International Law Commission to study an international judicial body to try genocide; a draft statute was prepared in 1951 but shelved over disagreement on the definition of aggression; the study was revived by the General Assembly in 1989, and the ILC completed a draft statute in 1994. On 17 July 1998 the Rome diplomatic conference adopted the Rome Statute of the International Criminal Court, with 120 states in favor, 7 against and 21 abstentions. The Statute entered into force on 1 July 2002 after the sixtieth instrument of ratification was deposited, establishing the International Criminal Court (ICC); the Court began operations in The Hague, the Netherlands, in 2003.

The Court has jurisdiction over the most serious crimes of concern to the international community as a whole, falling into four categories: genocide, crimes against humanity, war crimes and the crime of aggression. The definition of the crime of aggression and the conditions for exercising jurisdiction were set out in the Kampala amendments adopted at the 2010 Review Conference. In 2017 the Assembly of States Parties adopted resolution ICC-ASP/16/Res.5 by consensus, activating the Court's jurisdiction over the crime of aggression as of 17 July 2018.

The Court consists of the Presidency, the judicial divisions (Appeals, Trial and Pre-Trial divisions, with 18 judges), the Office of the Prosecutor and the Registry; judges are elected by the Assembly of States Parties for nine-year terms. The Rome Statute establishes the principle of complementarity: the Court complements, rather than replaces, national criminal justice systems, and may act only where national justice is unwilling or unable genuinely to carry out proceedings. The Prosecutor may open an investigation through three routes: referral by a State Party, referral by the UN Security Council, or proprio motu investigation.

Public sources report 125 States Parties to the Rome Statute; countries including China and the United States are not States Parties. The Court aims to hold individuals criminally responsible for the gravest international crimes, to end impunity and to help prevent such atrocities from recurring.

## Proposition

This is a peace and international-justice topic for which no mathematical statement suitable for formal verification in Mathlib exists, so no Lean proposition is set.

In plain language, the open questions are: how to strengthen universal participation and international cooperation in the permanent international criminal accountability system under different legal traditions, levels of development and political environments; how to assess the actual effect of prosecutions, convictions and victim redress in preventing the recurrence of similar atrocities; and how to preserve the authority and sustainability of the international rule of law and the impunity-ending mechanism amid continuing sovereignty disputes and major-power non-cooperation.

## Expected Contribution

- To outline the timeline of the Rome Statute's adoption, entry into force and operation, the scope of jurisdiction over the four core crimes, the definition and activation of aggression jurisdiction, the complementarity principle and the three referral routes.
- To distinguish the permanent international criminal court from adjacent directions: transitional justice and truth commissions, ad hoc tribunals such as the ICTY and ICTR, the International Court of Justice (ICJ), and individual human-rights judges or advocates, supporting later topic extensions and cross-checking.
- To record traceable public sources as a background snapshot for policy research, advocacy and teaching on international criminal law, the international rule of law and peace issues.

## Limits and Risks

- The Court is not a UN subsidiary body but an independent international organization with international legal personality; its jurisdiction depends on cooperation by States Parties and domestic-law alignment, and is limited for cases involving nationals of, or conduct on the territory of, non-States Parties.
- Ratifications of the aggression amendments remain limited; for States Parties that have not ratified the Kampala amendments, the Court's jurisdiction over aggression cases involving their nationals or territory is constrained by Statute conditions.
- Enforcement of sentences, custodial placement and witness protection depend on member-state resources and political will; active cases face persistent sovereignty and jurisdiction disputes and external political pressure.
- This repository is a topic-selection snapshot and does not represent original legal advice, a policy position or a stance on any specific case.
- Boundaries: transitional justice and truth commissions are covered as a separate topic; the anti-torture convention, women-peace-and-security and child-rights treaty directions are covered separately. The 2026 Nobel Peace Prize was awarded to former ICC judge Navi Pillay in the field of international law; it is listed as an avoided comparator, not a candidate for this topic. As an institution, the ICC has not received the Nobel Peace Prize as of this repository's creation.

## Honesty Note

The likely-to-be-considered framing is a topic-selection judgement based on public visibility, influence and existing milestones. It is not a prediction of any prize and does not represent original research or policy output. The cloud runtime has no Lean toolchain or Mathlib cache, so a lake build is not guaranteed to pass; this repository contains no compilable proof target. No credentials, tokens or passwords are stored or committed in this repository.

## References

1. ICC — Rome Statute of the International Criminal Court (adopted 17 Jul 1998, in force 1 Jul 2002; four crimes; 2010 aggression amendment): https://www.icc-cpi.int/publications/core-legal-texts/rome-statute-international-criminal-court
2. ICC — Building a more just world (four crimes, ending impunity, States Party support, first judges 2003): https://www.icc-cpi.int/morejustworld/
3. ICC Assembly of States Parties — Twenty-fifth Anniversary of the Rome Statute address (123 States Parties; 2010 Kampala aggression definition; 2017 activation): https://asp.icc-cpi.int/sites/default/files/asp_docs/Portugal.A25.17July23.1711.pdf
4. ICC Assembly of States Parties — Report of the Working Group on Kampala amendments (aggression jurisdiction activated by 2017 resolution, from 17 Jul 2018; 125 States Parties, 48 Kampala ratifications): https://asp.icc-cpi.int/sites/default/files/asp_docs/ICC-ASP-S-1-2-ENG.pdf
5. UN Audiovisual Library of International Law — Rome Statute: status, Article 8 bis aggression (Kampala 2010), jurisdiction triggers: http://legal.un.org/Avl/HA/rsicc/rsicc.html
6. Embassy of the PRC in the Netherlands — International Criminal Court (operations in The Hague from 2003; 18 judges; China not a party; 125 States Parties, Mar 2026): https://nl.china-embassy.gov.cn/chn/gjf/202603/t20260317_11876381.htm
7. UN Chinese language — Rome Statute Articles 5, 6 and 7: https://www.un.org/zh/documents/treaty/A-CONF-183
8. NobelPrize.org — 2026 Peace Prize, Navi Pillay (avoided comparator, not a candidate for this topic): https://www.nobelprize.org/prizes/peace/2026/summary/

## Repository Structure

- README.md: Chinese summary (this file's counterpart).
- README.en.md: English summary aligned section by section with the Chinese version.
- lakefile.toml: Lean 4 project configuration; default target and library name NobelDaily.
- lean-toolchain: toolchain version leanprover/lean4:v4.37.0-rc1.
- .gitignore: ignores .lake, *.olean, *.ilean, lake-manifest.json, .lakebuild.
- CHANGELOG.md: version history (bilingual).
- This Peace topic does not include Topic.lean: the subject has no suitable mathematical formalization.

## License

Apache License 2.0.
