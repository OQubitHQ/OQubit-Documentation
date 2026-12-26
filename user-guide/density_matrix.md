# Density Matrix

## 1. Introduction

A **density matrix** (or density operator) is a mathematical representation of a quantum state. Unlike a state vector, which describes a pure quantum state, a density matrix can represent both pure and mixed quantum states.

Density matrices are particularly useful when working with quantum noise, decoherence, measurement, and quantum channels.

## 2. Mathematical Representation

A density matrix is represented by:

$$
\rho = \sum_i p_i |\psi_i\rangle\langle\psi_i|
$$

Where:

- $(\rho)$ is the density matrix.
- $(p_i)$ is the probability of the system being in state $(\psi_i\rangle)$.
- $(|\psi_i\rangle)$ is a quantum state.
- $(\sum_i p_i = 1)$.

For a pure state:

$$
\rho = |\psi\rangle\langle\psi|
$$

## 3. Properties of Density Matrices

A valid density matrix must satisfy three fundamental properties.

### Hermiticity

$$
\rho = \rho^\dagger
$$

### Positive Semidefiniteness

$$
\langle\phi|\rho|\phi\rangle \geq 0
$$

for every state $(|\phi\rangle)$.

### Unit Trace

$$
\operatorname{Tr}(\rho)=1
$$

## 4. Example: Qubit $|0\rangle$

For:

$$
|0\rangle =
\begin{bmatrix}
1\\
0
\end{bmatrix}
$$

The density matrix is:

$$
\rho = |0\rangle\langle 0|
$$

$$
\rho =
\begin{bmatrix}
1&0\\
0&0
\end{bmatrix}
$$

## 5. Example: Qubit $|+\rangle$

The plus state is:

$$
|+\rangle =
\frac{1}{\sqrt{2}}
\begin{bmatrix}
1\\
1
\end{bmatrix}
$$

Its density matrix is:

$$
\rho =
\frac{1}{2}
\begin{bmatrix}
1&1\\
1&1
\end{bmatrix}
$$

## 6. Pure and Mixed States

A pure state satisfies:

$$
\operatorname{Tr}(\rho^2)=1
$$

A mixed state satisfies:

$$
\operatorname{Tr}(\rho^2)<1
$$

The quantity $(\operatorname{Tr}(\rho^2))$ is called the purity of the state.

## 7. Unitary Evolution

When a quantum system undergoes a unitary operation $(U)$, its density matrix evolves as:

$$
\rho' = U\rho U^\dagger
$$

This describes the evolution of a quantum state under an ideal quantum operation.

## 8. Density Matrices in OQubit

OQubit provides density-matrix functionality for representing and working with quantum states.

A density matrix can be used alongside quantum channels and noise models to study quantum-system evolution.

**Important:** Allocating a matrix of a particular dimension does not necessarily initialize it as a valid quantum state. Always use the appropriate initialization functionality and ensure that the density-matrix properties are satisfied.

## 9. Related Documentation

- [Quantum Channel](quantum_channel.md)
- [Noise](noise.md)
