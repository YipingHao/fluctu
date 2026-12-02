# fluctu

fluctu is a Split-Stream Control-Flow Graph ISA. This repository contains its specification and learning materials.

## Introduction

A single core in a modern high-performance out-of-order CPU contains roughly 500 million transistors, yet averages only about two instructions per cycle (IPC) on general-purpose workloads. This suggests a remarkable amount of waste: a 64-bit integer arithmetic logic unit (ALU) contains only about 25,000 transistors. In other words, a single core has 10,000 times as many transistors as two such ALUs combined. Of course, anyone with a background in computer architecture can point out that the ALU is only a small part of a processor. Multipliers, floating-point units, branch prediction, the cache hierarchy, out-of-order execution machinery, and prefetchers are all essential to a high-performance core.

The problem is that 500 million transistors is an enormous number. Could joint innovation in instruction sets and microarchitecture yield a new design that matches the single-core performance of the strongest out-of-order processors on conventional CPU workloads, while using far less core area and power—perhaps with only 100 million transistors?

That is the motivation behind this project: to document a distinctive instruction set and its microarchitecture. The processor's limits on instruction-level parallelism and clock frequency are set by the software above it and the fabrication process beneath it, respectively; neither limit would be higher than that of a conventional processor. It could, however, have a steeper performance–area curve than conventional designs, substantially reducing cost or allowing more cores to be integrated while retaining excellent single-core performance.

We call this a Split-Stream Control-Flow Graph ISA. Control-flow graphs are a common way to organize programs in the middle and back ends of compilers; we turn that representation into an instruction set. Its instructions are divided into control-flow instructions and computation instructions, with each group stored separately in memory. This separation is the origin of the name's “split-stream” prefix.

The name “control-flow graph instruction set” brings dataflow graph instruction sets to mind. At the ISA level, they may indeed be its closest relatives; at the microarchitectural level, however, it is closely related to conventional superscalar processors. A control-flow graph instruction set can be described as an ISA tailored to a superscalar microarchitecture—or as an ISA designed by working backward from that microarchitecture. One of the core strengths of superscalar microarchitectures may be their ability to accommodate classic CISC and RISC instruction sets, which could explain why so few researchers have taken the reverse approach of tailoring a dedicated ISA to them.

A microarchitecture for a Split-Stream Control-Flow Graph ISA remains dynamic at runtime. It still has conventional hardware structures such as a branch predictor, a memory-dependence predictor, register renaming, multiple-instruction issue per cycle, and the reorder buffer (ROB), and it still uses them to exploit as much instruction-level parallelism as possible. It therefore requires no special class of workloads, nor does it leave everything to the compiler and programmer as VLIW does. The compiler does only what is easy for a compiler to do, preserving both general-purpose capability and performance. The difference is that fluctu gives these structures assistance that conventional ISAs cannot provide. The simplest example is its combination of block-local and global registers, together with the corresponding single-write, multiple-read constraints. This frees register renaming from the overwrite-and-bypass problem: logic depth does not grow with issue width, and circuit size grows only linearly with it. As a result, renaming and decoding 16 instructions in a single cycle is no longer a design burden and can be completed with sufficiently low latency.

A typical fluctu processor might have no more than nine pipeline stages, each with a short delay, while issuing one control-flow instruction plus 16 computation instructions per cycle.

Although fluctu does not determine dependencies between instructions statically in the way traditional VLIW does, its ISA specification exposes more hardware characteristics than conventional CISC or RISC instruction sets. This clearly intensifies the tension among evolution, compatibility, and general-purpose capability. Our approach is to build a two-level instruction-set system similar to PTX–SASS, treating fluctu purely as a “physical-layer ISA” that no longer bears the constraints of compatibility and general-purpose capability. The virtual instruction set we have chosen is another independent project, called vacuum. vacuum is being developed alongside this project. The two are logically independent, but there is some one-way coupling: for example, this project's memory consistency model is inherited from vacuum. Readers exploring the design in greater depth will therefore need to become familiar with vacuum.

## Repository Contents

| Location | Contents |
| --- | --- |
| [spec/](spec/00-preface.md) | The specification. Rigorous and self-contained, it defines terms before using them and maintains all rules and open issues. Start with [00 Preface and Contents](spec/00-preface.md). |
| [docs/](docs/README.md) | Learning materials. Built around examples and diagrams, they prioritize readability and introduce no constraints of their own. Start with [Understanding fluctu Through Program Paths](docs/01-machine-model.md). |
| [draft/](draft) | Historical discussions and superseded proposals, no longer a basis for the current design. |
| [intro.md](intro.md) | Background on split-stream instruction sets and ideas for their microarchitecture. |

The relationship between the specification and the learning materials is straightforward: design changes go into spec first, then docs and the diagrams are updated to match. If the two conflict, spec takes precedence.

## Project Status

This project is maintained by hobbyist hyper@dicp.ac.cn, with updates on an irregular schedule. Specifications for most instructions other than those related to memory should be written down in the near term; an assembler, simulator, and example Verilog implementation may take longer.

The documentation itself is also under development and continues to change. Particularly interested readers can use an LLM to help them understand the portions already developed.

## License

MIT License. If anyone is reading this, feel free to use it for whatever you like.
