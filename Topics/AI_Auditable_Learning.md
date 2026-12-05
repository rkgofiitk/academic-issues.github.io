## AI-Aware Auditable Learning Model for Computing Education

[Blog Index](../index.md)

### Introduction
Recent controversies around [AI-assisted cheating reported at leading institutions such as IIT Bombay](https://www.newindianexpress.com/explainers/2026/Oct/16/when-ai-becomes-part-of-academic-work-what-counts-as-cheating) have raised serious concerns about learning outcomes in undergraduate studies. As an ad hoc measure to prevent students from using AI, [IIT Kanpur reportedly deployed signal jammers inside exam halls](https://www.instagram.com/reel/DgCCpXOSDVW/). Elite institutions in India and elsewhere are struggling to respond to rapid adoption of generative AI among students. 

The challenge that confronts the teaching fraternity extends beyond the preservation of the integrity of the learning process. Instructors are struggling to design AI-proof assignments. Education, particularly computer science education, has largely adopted a defensive posture in response to AI, focusing on detection, restriction, and prevention. This approach is unlikely to succeed. 

### AI-Induced Pedagogical Disruption
The [AI-driven disruptions in education](https://ieeexplore.ieee.org/abstract/document/11167254/) are not primarily technological but pedagogical. As the cost and effort to produce software artifacts are drastically reduced, the focus of grading in undergraduate computing education should shift from production of artifacts towards an auditable process of design, specification, testing, verification, and quality assurance. 
 
Educators realize that a substantial portion of conventional undergraduate assignments can be solved using AI agents. However, there has been little discussion to date on approaches to reorient undergraduate programs in an AI-rich environment. Instead, many institutions responded to the challenge by expanding their academic offerings into emerging fields, such as Cybersecurity, Physical AI, and Robotics. However, merely expanding academic programs is unlikely to preserve distinctive learning outcomes for which the IITs are known. Even new programs would struggle to achieve their objectives if students increasingly rely on AI agents instead of genuine intellectual engagement. Rather, it is important to formulate AI-aware instructional processes to improve undergraduate curricula. A holistic update of the undergraduate academic curricula is essential to preserve the learning outcomes and keep them relevant to the AI-driven transformation.
### AI-aware Curriculum Development
Recognizing the impacts of generative AI on education,  [MIT established a committee to study its impacts on academic offerings](https://aiandeducation.mit.edu/) across undergraduate and graduate programs. Following extensive consultation with all stakeholders, the committee concluded that AI challenges the fundamental elements of the educational experience for students, including assignments, take-home examinations, office hours, study groups, and the assessment of learning. Increasing social isolation and reduced instructor-student interaction are also contributing to declining student confidence and weaker mastery over subjects. 

The committee argued that the growing reliance on AI should not be dismissed as academic misconduct. Rather, educational institutions should recast learning processes to accommodate an AI-rich environment. Its recommendations emphasized three priority areas: 
- Adapting educational practices to a ubiquitous world of AI, 
- Strengthening human and community-centered dimensions of learning, and
- Establishing mechanisms for continuous experimentation and improvement.
  
The important takeaway from the report is that sustaining educational quality in the AI era requires rethinking curricula, assessments, and instructional processes rather than restricting access to AI tools. 

### Programming in an AI-rich Environment
As a case study, consider [teaching introductory programming to undergraduate students](https://cacm.acm.org/opinion/teaching-novice-computing-and-programming-in-the-agentic-ai-era/). Problem-solving with AI agents is done through a series of natural-language prompts. The AI agent then compiles the prompts into executable code of the preferred choice. 

A conventional high-level programming language has a strict syntax and unambiguous semantics. On the other hand, natural language meaning is fuzzy and ambiguous. People may submit sloppy queries to an AI agent. Submitting sloppy code to a traditional compiler results in a rejection. This implies that prompts have their weaknesses and problems.

Teachers need to reconsider "what it means to be educated in computing." The outcome of learning should be that a trained computing professional can stand confidently behind the product they produce. While most engineering artifacts come with quality assurance, software comes with disclaimers. Ensuring quality will include not only correctness, but usability, testability, scalability, accessibility, and many other "-ilities." The students can implement designs and experiment with them using AI agents. 

Until now, creating code that compiles and executes has been considered hard. So, teaching software engineering was considered too advanced for first-year undergraduate students. There is a lack of collective experience among educators teaching software engineering to these students. However, as coding has become easier, it is possible to incorporate these "advanced concepts" into the introductory undergraduate programming course. 

For a concrete example, consider interface design. Introductory programming students lack the implementation skills and experience to build a meaningful user interface. So, interface design is deferred to a later stage of the computing education curriculum until recently. However, with AI assistance, students can specify interface design requirements and assess whether usability goals are met. They can iteratively alter the prototype implementation to produce a nice, acceptable interface. 

### AI as an Imperfect Probabilistic Synthesizer  
We begin developing a software system from a macro perspective and encounter several weaknesses and complexities. We refine it through requirements analysis, specifications, testing, and verification. 

Implementation is considered a primary challenge in traditional programming. Generative AI alters this assumption, as the burden of implementation is increasingly delegated to AI. As implementation becomes easier, the programming challenge shifts towards specification, constraint definition, evaluation, and verification. Therefore, the intellectual engagement lies in defining what the software would do and demonstrating that it does so correctly.  

With [AI agent-assisted programming](https://www.mdpi.com/1099-4300/25/6/888), software engineering education should start from the moment a student engages in AI-driven programming. Two important issues that instructors may consider when defining auditable learning artifacts are:
- An ambiguous programming language demands design and requirements engineering. 
- An imperfect probabilistic synthesizer demands extensive testing and verification.
  
Since an AI agent behaves like an imperfect probabilistic synthesizer,  any unpinned choice in prompts gives the AI agent a degree of freedom. The programming exercise becomes an art of constraining what AI agents would do. Students may demonstrate their competence through intermediate artifacts such as specification, test plans, interface designs, and verification strategies. These artifacts would form the basis of an auditable learning process.

### Auditable Learning as Assessment
We define [auditable learning](https://www.theiia.org/en/learning/) as a pedagogical approach in which students generate intermediate observable artifacts and remain accountable for submitting evidence of problem formulation, design reasoning, verification practice, and critical evaluation, independent of the final software. 

A student may produce excellent software but have a poor understanding of the system. Conversely, another student may produce imperfect software but have a stronger understanding of the reasoning and rationale behind it. From an educational perspective, the latter demonstrates deeper learning than the former. So, the evaluation becomes easier.

The introductory programming course could be structured as a sequence of meaningful (gradable) intermediate artifacts:
- Problem formulation and requirements
- Program interface design  
- Data models and architectural decisions.
- Test plan and test suites.
- Verification, evaluation, and performance trade-offs. 
- Reflection and defense of design decisions. 

The instructor may provide semi-structured specifications and let the students explore software quality attributes, such as usability, accessibility, maintainability,  scalability, and reliability. While students can receive assistance from AI in implementing the system, they remain accountable for producing evidence of intermediate artifacts.

### Conclusion
Computing education was designed for a world where producing software was considered a difficult challenge. Generative AI has fundamentally altered the assumption. As the cost of producing a sophisticated artifact decreases, the educational value of programming shifts towards design, specification, testing, verification, and quality assurance. Educational institutions will not succeed by merely preventing students from using AI, but by updating their academic curricula around it.

[Blog Index](../index.md)
