Notes from [7 things you don’t know about agile architecture]     

* `All architecture is design but not all design is architecture. Architecture represents the significant design decisions that shape a system, where significant is measured by cost of change` — Grady Booch . 
* It should have a feedback loop. It’s a cycle.    
  _Architecture is a hypothesis, that needs to be proven by implementation and measurement_ — Tom Gilb .    
  `Architecture is an expression of an idea. Your job is to test the idea. Prove that it works. What you can build is influenced and constrained by how you build it…and vice-versa. It’s expensive to know everything upfront. You need to be okay with going back often and making changes as you move forward with the project. Architectural thinking is based on knowledge, which requires learning. Learning occurs throughout a software development project. Development increments should be based on functionality rather than component structure.` . 
* Architectural definition is something that answers three questions:  
▪ What are the structural elements of the system?  
▪ How are they related to each other?  
▪ What are the underlying principles and rationale that guide the answers to the previous two questions?     
* Always think of 3 things that might go wrong
_Nothing is more dangerous than an idea, when you have only one idea_ — Émile-Auguste Chartier
 We should always understand the context and richness of the software that we are designing. Based on that, we should propose at least 3 things that might go wrong. We need to validate our hypothesis on these potential failures or errors. When we are making progress developing our software, we are gaining more knowledge from things that work and don’t work. We should be comfortable starting from the beginning if we noticed a flaw in the architecture.
 Architectural questions and considerations when redesigning our software:
▪ Where are the defects? Is there a reason they are distributed that way?
▪ Where are the ‘hard bits’? What makes them hard?
▪ Where are the ‘easy bits’? What makes them easy?
▪ What keeps changing? Why?
▪ What stays still? Why?

If you can’t think of three things that might go wrong with your plans, then there’s something wrong with your thinking — Jerry Weinberg


[7 things you don’t know about agile architecture]: https://link.medium.com/RE5wLCFozX
