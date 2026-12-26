
# Quantum Noise

## 1. Introduction

Quantum noise describes unwanted changes in a quantum system caused by interactions with its environment or imperfections in quantum operations.

Unlike ideal quantum gates, noisy operations can introduce errors and reduce the reliability of quantum computation.

OQubit provides noise-related functionality for studying noisy quantum systems.

## 2. Sources of Quantum Noise

Common sources include:

- Environmental interactions.
- Decoherence.
- Imperfect quantum operations.
- Thermal fluctuations.
- Measurement imperfections.

## 3. Noise and Density Matrices

Noise can be represented mathematically through transformations of density matrices.

For an input density matrix $(\rho)$, a noisy operation produces:

$$
\rho'=\mathcal{E}(\rho)
$$

Where $(\mathcal{E})$ is a quantum channel describing the noise process.

## 4. Bit-Flip Noise

Bit-flip noise changes the computational basis state through the Pauli-X operator.

The channel is:

$$
\mathcal{E}(\rho)
=
(1-p)\rho+pX\rho X
$$

Where:

- $(p)$ is the probability of a bit-flip error.
- $(X)$ is the Pauli-X operator.

Its Kraus operators are:

$$
E_0=\sqrt{1-p}I
$$

$$
E_1=\sqrt{p}X
$$

## 5. Phase-Flip Noise

Phase-flip noise changes the relative phase of a quantum state.

The channel is:

$$
\mathcal{E}(\rho)
=
(1-p)\rho+pZ\rho Z
$$

Where $(Z)$ is the Pauli-Z operator.

Its Kraus operators are:

$$
E_0=\sqrt{1-p}I
$$

$$
E_1=\sqrt{p}Z
$$

## 6. Bit-Phase-Flip Noise

Bit-phase-flip noise is represented using the Pauli-Y operator.

The channel is:

$$
\mathcal{E}(\rho)
=
(1-p)\rho+pY\rho Y
$$

Its Kraus operators are:

$$
E_0=\sqrt{1-p}I
$$

$$
E_1=\sqrt{p}Y
$$

## 7. Noise Probability

For the noise models described above:

$$
0\leq p\leq 1
$$

The parameter $(p)$ determines the probability associated with the corresponding error process.

- $(p=0)$: No error is introduced.
- $(p=1)$: The corresponding Pauli operation is applied with certainty.

## 8. Noise in OQubit

OQubit provides noise-related functionality that can be used with density matrices and quantum channels.

These components make it possible to investigate how noise affects quantum states and how quantum operations behave under non-ideal conditions.

## 9. Applications

Quantum noise modelling is useful for:

- Studying decoherence.
- Understanding quantum-system reliability.
- Exploring quantum error correction.
- Simulating imperfect quantum operations.
- Investigating quantum communication systems.

## 10. Related Documentation

- [Density Matrix](density_matrix.md)
- [Quantum Channel](quantum_channel.md)