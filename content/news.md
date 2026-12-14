---
title: "News"
draft: false
layout: standard
output:
  html_document:
    df_print: paged
  pdf_document: default
description: News from the Elgeti Lab
show_title_as_headline: false
---

<center>
<h1 class="f1">News</h1>
</center>


<!---
<h3 class="f3">TITLE</h3>
<i>DATE</i>
<br><br>
TEXT
<br><br>
<hr>
--->
<h3 class="f3">AT1R allosteric modulators accepted in Nature Chemical Biology</h3>
<i>December 10, 2026</i>
<br><br>

Great news from our collaboration with the Lefkowitz lab at Duke: our paper <i>"Conformational basis of functionally selective allosteric modulation of the angiotensin II type 1 receptor by small molecules"</i> was accepted in Nature Chemical Biology.

Drugs that block the angiotensin receptor AT1R are a mainstay of cardiovascular and renal medicine. Using DNA-encoded library screening, the team discovered the first small molecules that bind AT1R allosterically, outside the site where angiotensin binds. Cryo-EM, our DEER spectroscopy, molecular dynamics and mutagenesis together show where they bind and how they push G protein and β-arrestin signaling in different directions.

Until the paper is out, you can read the [preprint](https://doi.org/10.64898/2026.07.15.736838). Congrats to everyone involved!
<br><br>
<hr>

<h3 class="f3">Two new preprints: magnetosensitive maquettes and lipid nanoparticles</h3>
<i>November 25, 2026</i>
<br><br>

Two collaborations went online as preprints this month:

- <i>"Position-dependent conformational landscapes of flavin–tryptophan pairs in designed magnetosensitive protein maquettes"</i> with the Solov'yov group on [ChemRxiv](https://doi.org/10.26434/chemrxiv.15012238/v1). How a flavin and a tryptophan sit relative to each other inside a designed protein shapes how the pair responds to magnetic fields. This ties in with our HYP\*MOL project on flavin maquettes.
- <i>"Design of colipids with controlled lateral distance of head group moieties for targeting strategies in the field of lipid-based nanoparticles"</i> with the Wölk group on [bioRxiv](https://doi.org/10.64898/2026.11.09.765079). New colipids that control how far apart targeting groups sit on the surface of lipid nanoparticles.
<br><br>
<hr>

<h3 class="f3">Review published in Trends in Biochemical Sciences</h3>
<i>November 25, 2026</i>
<br><br>

Our review <i>"Receptors as biological sensors: a function-centered framework"</i>, written together with Torsten Schöneberg, Gunnar Kleinau, Norbert Sträter, Martin Lohse and Patrick Scheerer, is now online in [Trends in Biochemical Sciences](https://doi.org/10.1016/j.tibs.2026.10.012).
<br><br>
<hr>

<h3 class="f3">Congratulations, Lena!</h3>
<i>October 29, 2026</i>
<br><br>

Lena Krug has successfully completed her Bachelor's thesis in our lab: <i>"Building up hyperpolarization in LOV proteins with an observer spin"</i>. LOV proteins are blue-light sensors that briefly form strongly spin-polarized radicals when illuminated. Lena asked whether this polarization can be handed over to a nitroxide spin label attached nearby, which could make EPR spectroscopy far more sensitive. Along the way she learned protein expression and purification, site-directed spin labeling, UV/Vis and EPR spectroscopy, spin-labeled three iLOV variants and detected light-induced EPR signals. Her work lays the groundwork for the next experiments in this project.

Thank you for your dedication and persistence, Lena, and all the best for your Master's studies abroad!
<br><br>
<hr>

<h3 class="f3">Meet Munin, our research AI agent</h3>
<i>October 16, 2026</i>
<br><br>

<center>
<img src="../img/MuninAI.png" width="350"></img>
</center>

Munin is one of Odin's two ravens, who fly out over the world every day and bring back what they have seen. Our Munin does something similar for the lab: it is a self-hosted AI research assistant that reads, searches and computes for us. This is Markus' hard work, and the preprint describing it is now on [arXiv](https://arxiv.org/abs/2610.23480).

What Munin can do:

- Chat with a language model that knows our own paper collection and its citation graph
- Literature review: search papers and the web, and answer questions with citations that trace back to passages it actually read
- Deep research: long-running research jobs that return a cited report
- Coding: write and run Python for data analysis
- All of it on our own hardware with open-weight models, so unpublished data never leaves the lab

On literature questions, Munin's agent harness more than doubles the accuracy of the underlying model. Munin is open source, so other groups can run it on their own papers: see [muninai.org](https://muninai.org) and the code on [GitHub](https://github.com/elgetilab/munin).

We are convinced Munin will be a great help, both in our lab and across research consortia such as HYP\*MOL. Fantastic work, Markus!
<br><br>
<hr>

<h3 class="f3">Mahdi's MBD2 paper published in Nucleic Acids Research</h3>
<i>October 13, 2026</i>
<br><br>

How does a protein find and hold on to one specific mark in the genome? The epigenetic reader MBD2 selectively binds methylated CpG sites in DNA. Using extensive molecular dynamics simulations, our former postdoc Mahdi and coworkers watched MBD2 slide onto its target site within microseconds, and found that once bound it switches between two distinct stable states. Serine 189 acts as the switch: when it loses contact with the methylated DNA backbone, the protein shifts into a second state that binds less tightly but is just as selective. Complementary NMR and fluorescence polarization experiments confirmed the prediction.

A great collaboration with Erlangen, Potsdam and Chapel Hill. Read the full story in [Nucleic Acids Research](https://doi.org/10.1093/nar/gkag952). Congrats, Mahdi!
<br><br>
<hr>

<h3 class="f3">New paper in Structure: hidden GPCR conformations</h3>
<i>September 29, 2026</i>
<br><br>

<center>
<img src="../img/Structure2026.png" width="600"></img>
</center>

Intra-arrestin biased ligands of the angiotensin receptor AT1R can steer how the receptor engages β-arrestin. The ligand TRV026, for example, lets β-arrestin-1 bind the receptor tail but keeps it away from the receptor core. To see what the receptor looks like in this state, Julia built a computational protocol that combines our DEER data with deep learning-based structure prediction and molecular dynamics simulations. The result: all-atom models of TRV026-bound AT1R. A new clustering method then reveals which ligand-receptor contacts drive high-affinity binding and bias.

The approach is general. It can be used to check neural-network predictions against experiment, capture rare signaling states of membrane proteins, and point to receptor conformations worth targeting with new drugs.

Read it open access in [Structure](https://doi.org/10.1016/j.str.2026.09.003). Congrats, Julia!
<br><br>
<hr>

<h3 class="f3">New preprint: small-molecule allosteric modulators of AT1R</h3>
<i>July 16, 2026</i>
<br><br>

Angiotensin receptor blockers are a mainstay of cardiovascular and renal medicine. In a new [preprint](https://doi.org/10.64898/2026.07.15.736838) with the Lefkowitz lab at Duke and many colleagues, we describe the first small-molecule allosteric ligands of AT1R. Cryo-EM, DEER spectroscopy, molecular dynamics and mutagenesis together show where they bind and how they tune G protein and β-arrestin signaling in different directions.
<br><br>
<hr>

<h3 class="f3">Lab internship</h3>
<i>June 26, 2026</i>
<center>
<img src="../img/Carlotta.jpg" width="600"></img>
</center>
Carlotta joined our lab for a three-week internship as part of the BCH-0815 teaching module. It was an adventurous and productive journey, which was nicely summarised in the final presentation given by her today. 

<i>We were happy to have you around, Carlotta!</i>
<br><br>
<hr>
<h3 class="f3">Lab outing</h3>
<i>June 21, 2026</i>
<center>
<img src="../img/Lab outing collage.png" width="1000"></img>
</center>

On Sunday the lab swapped the bench and keyboard for bow and arrows. We spent the afternoon at an archery course on the Störmthaler See, followed by a picnic on the shore. One of the nicest lakes around Leipzig, and good weather to match.
<br><br>
<hr>

<h3 class="f3">Our paper on VDAC was just accepted in Protein Science</h3>
<i>June 19, 2026</i>
<center>
<img src="../img/VDAC2026.png" width="600"></img>
</center>

Lucie and Matthias met at UCLA, both PostDocs at that time. They started a project studying the structural 
dynamics of the voltage dependent anion channel VDAC using DEER. We investigated
the effect of the lipid membrane, changes in pH, mutations and hydrostatic pressure.

We acquired a huge amount of data, and as it comes, but did not find the one dramatic conformational change
which would explain VDAC's gating behavior. Both moved on to new positions, Lucie is back France and Matthias 
started his lab in Leipzig. With computational help from Julia and Alex at Leipzig, we were finally able to explain
the intricate mechanism of gating. It's rather subtle changes of the barrel shape.

Read the full story in [Protein Science](http://dx.doi.org/10.1002/pro.70677) and congrats to everyone involved!
<br><br>
<hr>

<h3 class="f3">Research Festival of Life Sciences in Leipzig</h3>
<i>June 18, 2026</i>
<br><br> 

<center>
<img src="../img/research_festival_leipzig2026.png" width="800"></img>
</center>

The Research Festival of Life Sciences in Leipzig is over, and our group was right in the middle of it with two posters:

- <i>"Enabling Nanomolar Affinity Measurements with EPR: From Model Proteins to GPCR Drug Targets"</i>
- <i>"Decoding GPCR Biased Signaling: Hidden Conformations Revealed by EPR Spectroscopy, Deep Learning, and Molecular Dynamics"</i>

One project is all wet-lab, the other lives on the computer, and the two fit together nicely: spectroscopy and simulation pulling in the same direction toward better GPCR drugs.

The day itself? Sunny, gorgeous, and frankly a bit too hot. The lunchtime ice cream break was less a treat than a survival strategy.

<br><br>
<hr>


<h3 class="f3">Matthias gives talk at DPG Spring Meeting</h3>
<i>March 11, 2026</i>

Matthias was invited to present at this year's Spring Meeting of the German Physical Society in Dresden, as part of the "Focus Session: Integrative Modeling" — a great opportunity to share our latest work with the broader community.
<br><br> 
<center>
<img src="../img/DPG2026.jpg" width="600"></img>
</center>

His talk focused on our recent research on Intra-Transducer Bias, covering how we identify and target relevant conformations. The presentation was well received, and sparked some great conversations with other integrative research groups — with potential collaborations already on the horizon.

Exciting times ahead!
<br><br>
<hr>


<h3 class="f3">New paper on Intra-arrestin bias published</h3>
<i>January 19, 2026</i>
<br><br> 

<center>
<img src="../img/JBC-2026.png" width="600"></img>
</center>

GPCRs are remarkable nano-processors: they bind and activate diverse transducer 
proteins—such as G proteins or arrestins—thereby triggering very different cellular responses. 
Certain ligands can bias this signaling by selectively stabilizing distinct receptor 
conformations and favoring one pathway over another.

Because arrestins themselves are multifunctional, we asked whether an additional 
layer of regulation might exist, an “intra-arrestin bias.” Indeed, we found that
two arrestin-biased ligands of the angiotensin II type 1 receptor (AT1R) stabilize 
strikingly different receptor conformations. This results in distinct AT1R–arrestin 
complexes and divergent functional outcomes. Great news for future drug discovery!

Julia and Mahdi did an outstanding job running and analyzing molecular dynamics 
simulations! This project was part of a great, longstanding collaboration with Laura Wingler's lab at Duke University. Read the full story [here](https://www.jbc.org/article/S0021-9258(25)02969-2/fulltext).
<br><br>
<hr>

<h3 class="f3">Markus’ Project Funded by the Hyp*MOL Consortium</h3>
<i>November 4-7, 2025</i>
<br><br> 

<center>
<img src="../img/Markus_Chemnitz.jpg" width="600"></img>
</center>

Markus needs serious GPU power to train his graph neural networks — so he applied for funding from the Hyp*MOL consortium to build our own mini-cluster.
His proposal was very well received and has been fully funded!

At this year’s Hyp*MOL status meeting, Markus presented the background and current progress of his project to the community.
Great job, Markus — way to go!
<br><br>
<hr>

<h3 class="f3">EPR Workshop in Krakow</h3>
<i>October 13-17, 2025</i>
<br><br> 

Our PhD students Dilara and Patricia recently traveled to Krakow (PL) to take part in the [International EPR Workshop](https://internationaleprworkshop.pl/).

The event offered a great mix of scientific exchange and networking opportunities. Dilara and Patricia met new colleagues, shared ideas, and presented their research to an engaged audience. They also took some time to explore the beautiful city of Krakow and sample its famous dumplings.

A special highlight: **Dilara received the prize for the best poster!** Congratulations, Dilara — a fantastic achievement!

<center>
<img src="../img/Dilara_Patricia_Krakow.png" width="1200"></img>
</center>
<br><br>
<hr>

<h3 class="f3">EPR Summer School 2025, Manchester</h3>
<i>September 1, 2025</i>
<br><br> 

<center>
<img src="../img/EPRSS_Manchester2025.png" width="1200"></img>
</center>

This summer, three of our students represented the Elgeti Lab at the EPR Summer School in Manchester.
Anna and Martin presented their poster “Investigating conformational equilibria and ligand binding using EPR spectroscopy”, while Sebastian showcased his latest results on “Characterization of flavoprotein mr5411 with transient CW-EPR”.

Beyond the scientific program, the Summer School offered a fantastic chance to connect with fellow graduate students, exchange ideas with leading EPR experts from academia and industry, and develop new skills in lectures and masterclasses. And, of course, our team also found time to explore Manchester — enjoying the city’s atmosphere and creating new friendships along the way.
<br><br>
<hr>

<h3 class="f3">Pharmacy Science Day 2025</h3>
<i>July 8, 2025</i>
<br><br> 

<center>
<img src="../img/PharmacyScience2025.png" width="600"></img>
</center>

At this year's PSD, Patricia shared some insights into the power of EPR spectroscopy for investigating signaling proteins. Her practice paid off - no sign of nervousness, just having fun!

All other lab members presented their work on posters - afterwards there was food and drinks to meet fellow students and PIs or discuss potential collaborations. Looking forward to next year!
<br><br>
<hr>

<h3 class="f3">Patricia Schmidt successfully defended her Master's thesis</h3>
<i>June 23, 2025</i>
<br><br> 

Today, Patricia defended her Master's thesis for which she is investigating the conformational dynamics of arrestin. The initial results are very exciting and I am sure that Patricia's passion for arrestin will pay off!
<br><br>
<hr>

<h3 class="f3">Anna Krauspe defended her Master's thesis</h3>
<i>May 26, 2025</i>
<br><br> 

<center>
<img src="../img/Anna_Krauspe_defense.png" width="600"></img>
</center>

Anna successfully defended her master's thesis today. Her thesis was about the effects of solid-support attachment on MBP ligand binding.
Keep up the good work!

Afterwards, we celebrated her at the beer garden, along with the nice weather!

<br><br>
<hr>

<h3 class="f3">Ivan Yushin joins the Elgeti Lab</h3>
<i>January 27, 2025</i>
<br><br> 

Ivan Yushin joins the Elgeti Lab as a PhD student. He will work on developing <i> a new EPR flow system for ligand screening using 3D printing technology </i>. Having a strong background in computational chemistry, he will also work on creating <i> parameters for spin labels for Molecular Dynamics simulations </i>.

We are happy to have Ivan with us now!

<br><br>
<hr>

<h3 class="f3">Dr. Markus Fischer joins the Elgeti Lab</h3>
<i>December 1, 2024</i>
<br><br> 

Markus Fischer joins the Elgeti Lab as a postdoctoral researcher. Markus has a strong background in physics and machine learning. In his research, Markus will focus on <i>developing methods to search for allosteric pockets in GPCRs and the design novel allosteric binding agents for them.</i> 

Welcome, Markus!

<br><br>
<hr>

<h3 class="f3">SFB1423 Winter Retreat</h3>
<i>December 5, 2024</i>
<br><br> 

Our group attended the SFB1423 Winter Retreat in Grimma. Doctoral students Dilara, Martin and Julia presented posters. 

Dilara talked about establishing protocols for the expression of Y2 receptors in E. coli and HEK cells, and shared future plans. Martin reported on the technique for selecting spin labeling sites in protein molecules. He also presented a newly developed method to study the ligand-dependent conformational equilibria using DEER. Julia presented an updated version of the integrative approach to construct all-atom structural models of rare GPCR conformations from sparse DEER data. And Matthias gave talks on allosteric modulation of GPCRs and the role of conformational equilibria in signalling. 

The retreat was full of discussions, sharing practical insights between members of the GPCR community. Thank you all for your work and participation!

<br><br>
<hr>


<h3 class="f3">Martin Buhlmann joins the Elgeti lab for his PhD</h3>
<i>September 26, 2024</i>
<br><br>

This week, Martin Buhlmann presented and successfully defended his master’s thesis titled: “<i>Exploring the Conformational Landscape of Maltose Binding Protein Using EPR Spectroscopy</i>” in which he applied a novel theoretical framework to study the ligand binding to the model protein MBP.

We are excited to keep Martin as a PhD student. He will be part of the collaborative research center "Structural Dynamics of GPCR Activation and Signaling" (SFB 1423).

<br><br>
<hr>


<h3 class="f3">German Biophysical Society Meeting 2024</h3>
<i>September 25, 2024</i>
<br><br>

<center>
<img src="../img/DGfB2024_doctoral_students.jpg" width="600"></img>
</center>

Our group attended the German Biophysical Society Meeting 2024. Doctoral students Dilara, Julia and Sebastian presented their posters, Matthias gave a talk in the GPCR session. 

During the three day meeting, we had many discussions with interested attendees, and had a good time with our colleagues. Thanks to the organizers for this great conference!

<br><br>
<hr>


<h3 class="f3">New review on structural modeling using EPR constraints</h3>
<i>September 16, 2024</i>
<br><br>

<center>
<img src="../img/eLife2024.jpg" width="600"></img>
</center>

In preparation for Julia's PhD work, we wrote a review about structural modeling using EPR constraints. It was very interesting and important to summarize what's out there and which tools are missing. Today it's finally out in <i>eLife</i>. (<a href="https://elifesciences.org/articles/99770">read online</a>). Great job, Julia!
<br><br>
<hr>


<h3 class="f3">Pharmacy Science Day 2024</h3>
<i>July 3, 2024</i>
<br><br>

<center>
<img src="../img/PharmacyScience2024.jpg" width="800"></img>
</center>

Graduate students from the Elgeti lab presented their work at Leipzig University's first Pharmacy Science Day. Julia, Dilara and Sebastian showed posters, Martin gave a talk. Great job all of you!
<br><br>
<hr>


<h3 class="f3">Lab interns</h3>
<i>June 21, 2024</i>
<br><br>

<center>
<img src="../img/Interns2024.jpg" width="600"></img>
</center>

Master students Lisa, Kristin, Ludwig and Anna joined the lab for an internship (module BCH-0815). They each gave excellent project presentations! We all enjoyed having you in the lab, great work!
<br><br>
<hr>

<h3 class="f3">New paper on structural underpinnings of the µ-opioid receptor activation</h3>
<i>April 10, 2024</i>
<br><br>

<center>
<img src="../img/Nature2024.jpg" width="600"></img>
</center>

Our collaborative project on the structural underpinnings of super-efficacy at the µ-opioid receptor was recently published in <i>Nature</i> (<a href="https://doi.org/10.1038/s41586-024-07295-2">read online</a>). Many thanks to the Kobilka (Stanford) and Chen (Tsinghua) labs for a great collaboration. Check out the University of Leipzig's press release <a href="https://research.uni-leipzig.de/sfb1423/insight-into-the-molecular-causes-of-different-functions-of-the-opioid-receptor/">here</a>!
<br><br>
<hr>

<h3 class="f3">Sebastian Krebs presents poster at RSC ESR Conference</h3>
<i>April 9, 2024</i>
<br><br>
Doctoral student Sebastian Krebs presented his poster, "Flavormaquettes with observer spin label for hyperpolarization EPR spectroscopy", at the Annual Meeting of the ESR Spectroscopy Group of the Royal Society of Chemistry at Warwick University. This work is part of the collaborative research grant <a href="https://www.hypmol.net/b7/">"Hyperpolarization in molecular systems"</a>. Great work, Sebastian!
<br><br>
<hr>



<h3 class="f3">Martin Buhlmann joins the lab</h3>
<i>March 1, 2024</i>
<br><br>
Martin Buhlmann, chemistry Master student from Leipzig, has joined the Elgeti lab for his thesis. Martin's research will focus on SDSL-EPR and different ligand binding modes in dynamic proteins. Welcome, Martin!
<br><br>
<hr>

<h3 class="f3">New paper sugar on transport by sodium glucose transporter vSGLT</h3>
<i>November 18, 2023</i>
<br><br>

<center>
<img src="../img/NatComm2023.jpg" width="500"></img>
</center>

In this project, we integrated DEER experiments with sugar uptake measurements, electrostatic calculations and kinetic modeling to evaluate the effect of membrane potentials on vSGLT structure and transport activity.
Many thanks to the Abramson (UCLA) and Grabe (UCSF) labs for a great collaboration. Read the article in <i>Nature Communications</i> (<a href="https://www.nature.com/articles/s41467-023-43119-z">read online</a>).
<br><br>
<hr>


<h3 class="f3">Dilara Ögütcü joins the lab</h3>
<i>November 1, 2023</i>
<br><br>
Dilara Ögütcü has joined the Elgeti Lab as a doctoral student. Dilara's research is focused on the structural dynamics of neuropeptide Y receptors, and she will participate in the integrated research training program offered by SFB1423 (<a href="https://research.uni-leipzig.de/sfb1423/a03-elgeti-schmidt/">link</a>). Welcome, Dilara!
<br><br>
<hr>


<h3 class="f3">Julia Belyaeva receives SECAI fellowship</h3>
<i>July 1, 2023</i>
<br><br>
Julia Belyaeva, a doctoral student in the Elgeti Lab, received a fellowship from the School of Embedded Composite Artificial Intelligence (SECAI; <a href="https://secai.org/de">https://secai.org/de</a>). The fellowship will support her doctoral studies at Leipzig University, which are focused on “Teaching artificial intelligence about protein dynamics.” Congrats, Julia!
<br><br>
<hr>


<h3 class="f3">Elgeti Lab featured by the University of Leipzig</h3>
<i>June 23, 2023</i>
<br><br>
The Elgeti Lab was recently featured on the University of Leipzig's website. Check out the article <a href="https://magazin.uni-leipzig.de/en/en-detail-leipziger-universitaetsmagazin/artikel/der-grosse-magnet-im-keller-2023-05-17">here</a>!
<br><br>
<hr>
