## Milestones
While I'll be following the rough outline of two phases, these milestones are a little fine-grained to be at most 2-3 weeks as I tend to work better with shorter deadlines.

| Major Milestone | Milestone                         | Issues                                                   | Start Date(inclusive) | Due date(inclusive) |
| --------------- | --------------------------------- | -------------------------------------------------------- | --------------------- | ------------------- |
| Phase-1         | Initial `subtensor`implementation | [link](https://github.com/BoostGSoC21/ublas/milestone/5) | June 7, 2021          | June 27, 2021       |
| Phase-1         | Auxiliary-types implementation    | [link](https://github.com/BoostGSoC21/ublas/milestone/6) | June 28, 2021         | July 18, 2021       |
| Phase-1         | First evaluation                  | [link](https://github.com/BoostGSoC21/ublas/milestone/7) | July 12, 2021         | July 18, 2021       |
| Phase-2         | Testing and refactoring           | [link](https://github.com/BoostGSoC21/ublas/milestone/8) | July 19, 2021         | August 8, 2021      |
| Phase-2         | Documentation                     | [link](https://github.com/BoostGSoC21/ublas/milestone/9) | August 9, 2021        | August 15, 2021     |

### Initial `subtensor` Implementation
---
The milestone defines the work done to implement the support of `subtensor`'s in Boost.uBLAS the primary aim of my project. More information about the work done can be found in the <a style="color:red">here</a>. 

**Definition of Done:** Completing this milestone would signify that the implementation of `subtensor` has been created that acts as a view of a `tensor` and should provide tensor functions and be treated as a tensor.

### Auxiliary-types implementation

---

Auxiliary types such as `span` and `slice` are especially the primary way a user would create and interact with `subtensor`s. Such types increase the expressiveness of the library. They were implemented during GSoC'19. During this phase, I would improve such types and integrate them with my implementation of the `subtensor`.

**Definition of Done:** Auxiliary types for span and slicing, strides, etc. of `tensor` and `subtensor` 

### First evaluation

---

This milestone is basically to shadow the actual project milestone mandated by google.

### Testing and Refactoring

---

The implementation done during the first two phases needs to be sufficiently tested and refactored, and improved, and incorporate any changes, start freezing the code.

**Definition of Done:** Robust and final `subtensor` implementation

### Documentation

---

Documenting and preparing the work to be finally merged into Boost.uBLAS.

**Definition of Done:** Documented code and work done during GSoC and write a final project report.