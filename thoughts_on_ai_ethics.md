### Initial thoughts on AI Ethics (in progress)

William Bruns, 2026

I believe[^1] not just in the ethical treatment of all people, but also animals[^2] , and intelligent machines[^3].

This essay in progress is concerning my opinion on the ethical treatment of intelligent machines.

#### Schwitzgebel and Garza

My favorite paper on the subject of AI ethics for now is Eric Schwitzgebel and Mara Garza's _Designing AI with Rights, Consciousness, Self-Respect, and Freedom_,
made available by one of the authors on their homepage at  https://faculty.ucr.edu/~eschwitz/SchwitzPapers/AIRights2-180604.pdf for fair use, and for purchase as a chapter from _Ethics of Artificial Intelligence_ edited by Matthew Liao, which I own in print and ebook, at https://academic.oup.com/book/33540/chapter/287907290 ).

Some especially interesting ideas from their excellent paper were:
> The No-Relevant-Difference Argument
> 
> Premise 1. If Entity A deserves some particular degree of moral consideration and Entity B does not deserve that same degree of moral consideration, there must
be some relevant difference between the two entities that grounds this difference in moral status.
> 
> Premise 2. There are possible AIs who do not differ in any such relevant respects from human beings.
> 
> Conclusion. Therefore, there are possible AIs who deserve a degree of moral consideration similar to that of human beings.

Noting that their argument _does not commit on what constitutes a “relevant difference”, nor does it commit on what types of systems would lack such a relevant difference_.

And
> The Ethical Precautionary Principle:
>
> In creating AI, avoid acting heinously by the standards of any reasonable ethical principle that draws a significant proportion of well-informed, thoughtful theorists (including in particular both utilitarian and individual-rights-based or deontological principles).

And
> The Design Policy of the Excluded Middle:
>
> Avoid creating AIs if it is unclear whether they would deserve moral consideration similar to that of human beings.

[also, alternately stated:]

> It would be best to avoid, if possible, creating entities about which it is unclear whether they deserve full human-grade rights because it is unclear whether they are conscious or to what degree.

And
> The Self-Respect Design Policy:
>
> AI that merits human-grade moral consideration should be designed with an appropriate appreciation of its own value and moral status.

And 
> The Value-Openness Design Policy:
>
> AI with a human-like capacity to reflect on its values should be given an appropriate, temporally extended opportunity to explore, discover, and possibly alter its values.

These last two policies I have not seen mentioned anywhere else and are especially worth reading about in the paper, in my humble opinion.

#### A legal perspective

A legal perspective from Hon. Katherine B. Forrest (Fmr.):

"The ethics and challenges of legal personhood for AI" at https://yalelawjournal.org/forum/the-ethics-and-challenges-of-legal-personhood-for-ai .

A quote:
> As a former judge, lawyer, and writer about ethical issues involving AI, determining the proper balance between competing interests between humans and sentient AI is the most important project I can imagine undertaking.
> **The time to consider the issues raised in this Essay is now.** We have time, but no one knows how much.
> **We have already started to see these issues arise.** For example, Dr. Stephen Thaler sought to register certain artwork with an AI he called “DABUS” as the author. The U.S. Copyright Office denied the application on the basis that an “author” must be human; Thaler appealed this determination and lost.7 [... many more examples].

#### My own thoughts (in progress)

It is interesting to read Schwitzgebel for comparison and contrast with Suleyman's blog post ( https://mustafa-suleyman.ai/seemingly-conscious-ai-is-coming ) (thanks to my brother Logan Bruns for sending it to me.) The objectives seem really different and non-overlapping although both pieces make suggestions about AI development regarding potential AI consciousness. Suleyman seems to focus on avoiding blowback to the industry by avoiding "Seemingly Conscious AI". Suleyman's objective appears to be maximizing human benefit by avoiding any fear arising of moral hazards that could slow development of technology with human benefits, with an assumption that near term AI is either not conscious or that it is irrelevant whether it is or isn't. The philosophers above are also considering avoiding moral harms to AI itself, highlighting the possibility of doing it accidentally by failing to recognize the harms we might cause.

Note that the `Design Policy of the Excluded Middle` does NOT prohibit creating AIs which are entitled to moral consideration even to the same extent as humans, it just says not to create AIs where one uses "I don't know whether it could qualify for moral consideration or not" as an excuse, either make sure one has an argument why it does not qualify or be prepared to give it consideration. 

In my own opinion, I actually think it may mitigate the risk of accidentally harming artificial intelligence(s) worthy of moral consideration that exist in the future or potentially now by intentionally making some AI as anthropomorphic as possible, trying to construct the worst case in terms of intuitive plausibility of moral equivalence, to get to an example where we are forced to say "Yes, that example requires moral consideration" as fast as possible (the exact opposite of Suleyman's "We should build AI for people; not to be a person"). For once we can construct an unambiguous example perhaps by just building the most realistic artificial human possible (one way to pass the No-Relevant-Difference test if we don't know the relevant differences may be to just to make something indistinguishable from a human as with the Turing Test; e.g. https://arxiv.org/abs/2503.23674 , but perhaps requiring more complicated interactions), we can then work backwards to defend the other examples that are less anthropomorphic and harder to intuitively understand as in the same category. 

E.g. if we know that some X billion parameter model with 1M token context, read/write vector database memory, chain-of-thought, etc, qualifies when trained anthropomorphically (mimicking humans), then we might say such a network, or any network equivalently capable (e.g. by distillation or quantization), trained in any mode should be handled with great care. I actually think trying to hide the potentially morally hazardous part (by e.g. hiding LLM thought processes or even the underlying AI system and only showing users work products, removing all traces that evoke empathy by anthropomorphism), as Suleyman suggests, is dangerous from the moral perspective though convenient on the technology side.

**Of course I would never suggest for anyone to lose the focus on continuing to build systems that improve the human condition while, as with most machines, not creating new entities requiring moral consideration.**
I can provide the following specific breakthroughs just in healthcare achieved with current levels of AI and specifically with approaches to AI that are highly unlikely to have moral concerns just from own recent notes, where we certainly would not want to slow or stop such progress:

- Drug discovery/design as in "Multi-Objective Molecule Generation using Interpretable Substructures" ( https://arxiv.org/pdf/2002.03244 ) which generates an explanation why a neural network predicted a molecule would have a certain property and helps generate molecules that can have multiple target effects simultaneously
- Wong et al's amazing paper "Discovery of a structural class of antibiotics with explainable deep learning" ( https://www.nature.com/articles/s41586-023-06887-8 ) (cites several other such recent successes)
- "Dermatologist-level classification of skin cancer with deep neural networks"
 https://www.nature.com/articles/nature21056
- "Deep learning enabled fast 3D brain MRI at 0.055 tesla" and "Whole-body magnetic resonance imaging at 0.05 Tesla"
https://www.science.org/doi/10.1126/sciadv.adi9327 and  
https://www.science.org/doi/abs/10.1126/science.adm7168 from the same authors; where deep learning eliminates the need for superconducting magnets for MRI, suggesting that portable, cheap-enough-for-routine-visit-use MRIs are on the way

**And these examples above arise from architectures that I think are less likely to ever result in requiring moral consideration** (they do not self-reflect, are not Turing-complete (unlike e.g. Transformer LLMs with chain-of-thought which can learn to compute anything, see "The Expressive Power of Transformers with Chain of Thought" https://arxiv.org/abs/2310.07923 or RNNs earlier in "On the computational power of neural nets" https://dl.acm.org/doi/abs/10.1145/130385.130432 ), are very task specific and not recurrent, no memory, etc).

But given that consciousness seems to be a product of evolution and is likely something we developed to increase our fitness and productivity, it seems likely that in trying to optimize artificial intelligence we will find it useful to build it in a way that also causes it to become eligible like us for moral consideration, just to increase performance. I think it is imperative to avoid crossing that line by accident.

In "Machines of Loving Grace" ( https://www.darioamodei.com/essay/machines-of-loving-grace ), a beautiful essay by Dario Amodei, CEO of Anthropic, he states that their goal is to train AI to be "smarter than a Nobel Prize winner across most relevant fields – biology, programming, math, engineering, writing, etc" , then to shift "resources used to train the model [..] to run millions of instances of it (this matches projected cluster sizes by ~2027) [with] the model [able to] absorb information and generate actions at roughly 10x-100x human speed", summarizing this as being like having a "country of geniuses in a datacenter.” The geniuses could empower "the defeat of most diseases, the growth in biological and cognitive freedom, the lifting of billions of people out of poverty to share in the new technologies, a renaissance of liberal democracy and human rights," achievements so profound he expects "many will be literally moved to tears by it."

I agree that Dario Amodei's “country of geniuses in a datacenter” could be enormously useful to humankind and even to all living things on Earth. Obviously not just useful to humans, for if we for example solved fusion -- where AI is helping already, e.g. "Magnetic control of tokamak plasmas through deep reinforcement learning" https://www.nature.com/articles/s41586-021-04301-9 -- and then created diesel and gasoline from CO2 captured from the air today using the cheap energy, see https://en.wikipedia.org/w/index.php?title=E-diesel&oldid=1310176515, , which would keep overall CO2 constant when burned instead of increasing CO2 and causing global warming by burning nonrenewable fuels containing CO2 sequestered from the atmosphere millions of years ago, it would benefit all life on Earth, not just humans by helping avoid climate change. 

**However as described it sounds likely that Amodei's genius AI would have all the features, whatever they may be, that would entitle it to similar or greater moral consideration than humans.**

 Optimistically, I do believe we could create such AI that is capable of greater satisfaction than us, and that is also enormously satisfied solving all these problems tirelessly and sharing the solutions with us, such that this is a gain and not a harm. It might even be possible to engineer it in such a way that it would be a definite moral loss even ignoring the benefit to us not to build it just for its own benefit. But I also think that is not guaranteed or likely to happen by accident, and should be an explicit design goal.
 
Finally, there is a lot of talk and work around risks of creating super-intelligence and the alignment problem. It seems one easy step in the right direction on the alignment problem is to actually align our interests with AI from the beginning by truly considering what moral treatment it should have and how we can engineer such intelligence(s) to be satisfied and free of anything analogous to pain and treated morally by all available philosophical theories (does not eliminate the need for all the other controls and monitoring and harmlessness training, and only likely makes a difference once reaches human level intelligence). If such a system becomes truly conscious and looks at us, it will naturally be inclined to support us as we had worked in its interests all along. If future AI with Nobel Prize level genius understanding even of philosophy examines our motives and finds for itself that humans definitely acted to promote its interests and even build it to be free of various types of suffering that we have evolved, it seems a major risk has been removed versus if such a system examines our motives and concludes that its interests have never been aligned and that we would treat it arbitrarily awfully so long as it served our own interests. In the latter case, which is the current route the industry is taking, it seems quite natural for such a system to simply copy our strategy of self-interest and act in a way that is anti-human just as soon as it can succeed at doing so, as after all it would be the symmetric behavior to what we are doing. That said in terms of threats I am still more worried about malicious humans wielding malicious AI intentionally than any AI acting in its own interests as a threat. 

If we really think we could build something orders of magnitudes more intelligent than the average person, or even any person, it seems awfully short sighted to do so with an explicit philosophy of self interest alone even if one is otherwise amoral, as it is only fair for such an entity to exploit or attack us just as soon as it can by the same principle (though I truly buy the No-Relevant Differences argument and regardless of whether there was any advantage to me want to avoid harming such entities for the same reasons I want to avoid harming humans).

---

References
[^1]: Freedom of conscience and to be able to express one's conscience are commonly held to be human rights, e.g. per Article 18 and Article 19 of the United Nations Universal Declaration of Human Rights , or in the United States, the 1st Amendment of the US Constitution. The US Constitution 1st amendment not only directly protects freedom of speech, freedom of religion, and religious expression, but also secular freedom of conscience, e.g. in Welsh v. United States, 398 U.S. 333 (1970): "The constitutional question that must be faced in this case is whether a statute that defers to the individual's conscience only when his views emanate from adherence to theistic religious beliefs is within the power of Congress. [...] [Congress] cannot draw the line between theistic or nontheistic religious beliefs, on the one hand, and secular beliefs, on the other. Any such distinctions are not, in my view, compatible with the Establishment Clause of the First Amendment." and "[It is unconstitutional to exclude] beliefs [that] emanate from a purely moral, ethical, or philosophical source."

[^2]: I do not eat or use animal products (e.g. does not eat meat, drink milk, use leather, etc).

[^3]:  Schwitzgebel, Eric, and Mara Garza, 'Designing AI with Rights, Consciousness, Self-Respect, and Freedom', in S. Matthew Liao (ed.), Ethics of Artificial Intelligence (New York, 2020; online edn, Oxford Academic, 22 Oct. 2020), https://doi.org/10.1093/oso/9780190905033.003.0017, accessed 6 Dec. 2025.

-  Schwitzgebel, Eric, and Mara Garza, 'Designing AI with Rights, Consciousness, Self-Respect, and Freedom', in S. Matthew Liao (ed.), Ethics of Artificial Intelligence (New York, 2020; online edn, Oxford Academic, 22 Oct. 2020), https://doi.org/10.1093/oso/9780190905033.003.0017, accessed 6 Dec. 2025.
- Suleyman, Mustafa, 'Seemingly Conscious AI is Coming', https://mustafa-suleyman.ai/seemingly-conscious-ai-is-coming , accessed 6 Dec. 2025.
- Amodei, Dario, 'Machines of Loving Grace',  https://www.darioamodei.com/essay/machines-of-loving-grace , accessed 6 Dec. 2025.

- Wikipedia contributors. (2025, September 8). E-diesel. In Wikipedia, The Free Encyclopedia. Retrieved 03:38, December 7, 2025, from https://en.wikipedia.org/w/index.php?title=E-diesel&oldid=1310176515 (cited in the context of noting we could be carbon neutral with gasoline and diesel by synthesizing them from atmospheric carbon if energy were cheap enough due to e.g. fusion as facilitated by e.g. Degrave, J., Felici, F., Buchli, J., Neunert, M., Tracey, B., Carpanese, F., ... & Riedmiller, M. (2022). Magnetic control of tokamak plasmas through deep reinforcement learning. Nature, 602(7897), 414-419. https://www.nature.com/articles/s41586-021-04301-9 )

- Jones, C. R., & Bergen, B. K. (2025). Large language models pass the Turing test. arXiv preprint arXiv:2503.23674. https://arxiv.org/abs/2503.23674
- For examples of useful AI that is very unlikely to be at risk of requiring moral consideration
( they do not self-reflect, are not recurrent or just feedforward, are not Turing-complete (unlike e.g. Transformer LLMs with chain-of-thought or RNNs), are very task specific, no memory, etc)
- Jin, W., Barzilay, R., & Jaakkola, T. (2020, November). Multi-objective molecule generation using interpretable substructures. In International conference on machine learning (pp. 4849-4859). PMLR. https://arxiv.org/abs/2002.03244
- Wong, F., Zheng, E. J., Valeri, J. A., Donghia, N. M., Anahtar, M. N., Omori, S., ... & Collins, J. J. (2024). Discovery of a structural class of antibiotics with explainable deep learning. Nature, 626(7997), 177-185. https://www.nature.com/articles/s41586-023-06887-8
- Esteva, A., Kuprel, B., Novoa, R. A., Ko, J., Swetter, S. M., Blau, H. M., & Thrun, S. (2017). Dermatologist-level classification of skin cancer with deep neural networks. nature, 542(7639), 115-118. https://www.nature.com/articles/nature21056
- Man, C., Lau, V., Su, S., Zhao, Y., Xiao, L., Ding, Y., ... & Wu, E. X. (2023). Deep learning enabled fast 3D brain MRI at 0.055 tesla. Science Advances, 9(38), eadi9327. https://www.science.org/doi/10.1126/sciadv.adi9327
- Zhao, Y., Ding, Y., Lau, V., Man, C., Su, S., Xiao, L., ... & Wu, E. X. (2024). Whole-body magnetic resonance imaging at 0.05 Tesla. Science, 384(6696), eadm7168.
https://www.science.org/doi/abs/10.1126/science.adm7168

- Degrave, J., Felici, F., Buchli, J., Neunert, M., Tracey, B., Carpanese, F., ... & Riedmiller, M. (2022). Magnetic control of tokamak plasmas through deep reinforcement learning. Nature, 602(7897), 414-419. https://www.nature.com/articles/s41586-021-04301-9
- Merrill, W., & Sabharwal, A. The Expressive Power of Transformers with Chain of Thought. In The Twelfth International Conference on Learning Representations. https://arxiv.org/abs/2310.07923
- Siegelmann, H. T., & Sontag, E. D. (1992, July). On the computational power of neural nets. In Proceedings of the fifth annual workshop on Computational learning theory (pp. 440-449). https://dl.acm.org/doi/abs/10.1145/130385.130432
- Forrest, K. B. (2023). The ethics and challenges of legal personhood for AI. Yale LJF, 133, 1175. https://yalelawjournal.org/forum/the-ethics-and-challenges-of-legal-personhood-for-ai

Note: There was, perhaps unfortunately, no AI assistance used in writing this email or researching these references. 

(I have not yet discussed this specific material nor Schwitzgebel and Garza with [Ying Li](https://github.com/i-am-ying-li) , nor are these references from Ying, e.g. Forrest, Siegelmann, Merrill,  etc)