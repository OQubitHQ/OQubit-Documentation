
# Quantum Channel

## 1. Introduction

A **quantum channel** is a mathematical model describing the evolution of a quantum system.

Quantum channels represent both ideal quantum operations and non-ideal processes involving noise, decoherence, and information loss.

They operate on density matrices and provide a general framework for describing quantum-system transformations.

## 2. Mathematical Representation

A quantum channel is represented by a completely positive trace-preserving (CPTP) map:

$$
\mathcal{E}(\rho)=\rho'
$$

Where:

- $(\rho)$ is the input density matrix.
- $(\mathcal{E})$ is the quantum channel.
- $(\rho')$ is the output density matrix.

## 3. Kraus Representation

A quantum channel can be expressed using Kraus operators:

$$
\mathcal{E}(\rho)
=
\sum_k E_k\rho E_k^\dagger
$$

Where $(E_k)$ represents a Kraus operator.

For a valid trace-preserving channel:

$$
\sum_k E_k^\dagger E_k=I
$$

Here, $(I)$ represents the identity operator.

## 4. Completely Positive and Trace-Preserving

A valid quantum channel must satisfy two important conditions.

### Complete Positivity

The channel must preserve positivity even when the quantum system is considered together with an arbitrary additional system.

### Trace Preservation

The channel must preserve the trace of a valid density matrix:

$$
\operatorname{Tr}(\mathcal{E}(\rho))
=
\operatorname{Tr}(\rho)
$$

For a normalized input state, the output must also have unit trace.

## 5. Unitary Quantum Channel

A unitary operation can be represented as a quantum channel with a single Kraus operator:

$$
E_0=U
$$

Therefore:

$$
\mathcal{E}(\rho)=U\rho U^\dagger
$$

This represents ideal quantum evolution.

## 6. Example: Bit-Flip Channel

The bit-flip channel applies the Pauli-X operation with probability $(p)$.

Its Kraus operators are:

$$
E_0=\sqrt{1-p}I
$$

$$
E_1=\sqrt{p}X
$$

The resulting channel is:

$$
\mathcal{E}(\rho)
=
(1-p)\rho+pX\rho X
$$

Where:

$$
0\leq p\leq 1
$$

## 7. Quantum Channels in OQubit

OQubit provides quantum-channel functionality for representing and applying quantum operations to density matrices.

Quantum channels can be used to explore transformations of quantum states and model non-ideal quantum-system behaviour.

## 8. Applications

Quantum channels are useful for:

- Quantum noise modelling.
- Quantum communication.
- Quantum error correction.
- Decoherence simulation.
- Quantum information processing.

## 9. Related Documentation

- [Density Matrix](density_matrix.md)
- [Noise](noise.md)
