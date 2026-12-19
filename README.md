# binder design, as a funnel

so, how does computational protein binder design actually work? here's a design campaign demo to show what i do :D \

i work on a binder design pipeline in a bioengineering lab. 
here is the general method 

![pipeline schematic](figures/01_schematic.png)

## the stages

| stage | what it does | tool class |
|---|---|---|
| **backbone generation** | invents 3D protein shapes positioned against the target surface, without deciding what they're made of | diffusion models (e.g. RFdiffusion) |
| **sequence design** | picks an amino acid sequence likely to fold into that shape | inverse folding (e.g. ProteinMPNN) |
| **energy filtering** | scores how tightly each design is predicted to bind, using a physics-based energy function | h-bond or other bond filtering |
| **structure prediction** | independently predicts what the designed sequence would actually fold into, and how confident it is about the interface | folding models (e.g. AlphaFold) |
| **wet lab** | the survivors get synthesised and tested | — |

two scores come out of the fourth stage: pLDDT, the confidence in the fold itself, and ipTM, the confidence in the interface between binder and target. a design coming out of this pipeline has to pass both scoring metrics! 

## what's not here

the target, the real score distributions, the production scripts, and other unpublished results... if you want to know about the actual project, ask me.
