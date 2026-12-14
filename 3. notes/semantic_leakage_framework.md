Mathematical Formalization of Semantic Leakage


1. Beyond Bit-Level Confidentiality

Classical cryptographic notions (such as IND-CPA / semantic security) guarantee that a polynomial-time adversary cannot distinguish ciphertexts of equal-length plaintexts. However, in multi-party and context-rich environments, an adversary \(\mathcal{A}\) rarely observes ciphertexts in isolation. Instead, \(\mathcal{A}\) combines:
• Observed cryptographic metadata / partial outputs \(Y = \mathcal{O}(X)\)
• Structural & contextual prior knowledge represented as a dependency graph \(G = (V, E)\)
• Strategic inference rules modeled via Bayesian updating.

2. Game-Theoretic Interpretation Model

We model the interaction between a Sender \(S\), a Receiver \(R\), and an Adversary \(\mathcal{A}\) as an asymmetric Signaling Game:
• State Space (\(\Theta \)): The set of underlying semantic meanings \(\theta \in \Theta\) drawn from a prior distribution \(\mu_0 \in \Delta(\Theta)\).
• Message / Signal Space (\(M\)): Encoded symbols or protocol transcripts \(m \in M\).
• Interpretation Function (\(I_R, I_{\mathcal{A}}\)): Maps observed signals and context graphs \(G\) to posterior belief distributions \(\mu_{\mathcal{A}}(\theta \mid m, G)\).

Definition (Context-Dependent Semantic Leakage)

Given a contextual knowledge graph \(G\) and an interpretation function \(I_{\mathcal{A}}\), the Semantic Leakage \(\mathcal{L}_{\text{sem}}\) of a protocol \(\Pi \) is defined via the divergence between the adversary's prior and context-conditioned posterior over the semantic space \(\Theta \):
\(\mathcal{L}_{\text{sem}}(\Pi \mid G)=\sup _{\sigma _{\mathcal{A}}}D_{\text{KL}}\Big(\mu _{\mathcal{A}}(\Theta \mid \Pi (X),G)\;\|{}\;\mu _{0}(\Theta )\Big)\)
where \(\sigma _{\mathcal{A}}\) denotes the adversary's optimal inference strategy at a Perfect Bayesian Equilibrium (PBE).

3. Research Objectives

1. Establish tight information-theoretic upper bounds on \(\mathcal{L}_{\text{sem}}(\Pi \mid G)\) for structured graphs \(G\).
2. Design Semantics-Aware Padding & Encoding Schemes that equalize posterior belief distributions across distinct semantic equivalence classes.
