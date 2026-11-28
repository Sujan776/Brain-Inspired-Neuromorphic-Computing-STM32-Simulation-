
# Brain-Inspired Adaptive Neuromorphic Computing System

### Seven-Neuron Spiking Neural Network Using STM32 Nucleo-C031C6

## Project Overview

This project implements a brain-inspired Neuromorphic Computing System using an STM32 Nucleo-C031C6 microcontroller.

The system uses a Seven-Neuron Spiking Neural Network (SNN) to simulate neuron activity, spike propagation, pattern recognition and synaptic weight adaptation.

The project is developed using the Arduino framework and tested through Wokwi simulation.

## Main Features

- Seven artificial LIF neurons
- Spiking Neural Network architecture
- Membrane potential integration
- Spike generation and propagation
- LOW, MEDIUM and HIGH pattern classification
- STDP-based synaptic weight adaptation
- Real-time Serial Monitor output

## Neuron Architecture

| Neuron | Function |
|---|---|
| N1 | Input Neuron |
| N2 | Low Feature Detector |
| N3 | Medium Feature Detector |
| N4 | High Feature Detector |
| N5 | Low Output |
| N6 | Medium Output |
| N7 | High Output |

## Input Classification

| ADC Range | Pattern |
|---|---|
| 0-1364 | LOW |
| 1365-2729 | MEDIUM |
| 2730-4095 | HIGH |

## Hardware Requirements

- STM32 Nucleo-C031C6
- Potentiometer
- USB Type-B cable

## Software Requirements

- Wokwi Simulator
- Arduino Framework
- Serial Monitor
- Arduino IDE or compatible editor

## Circuit Connections

| Potentiometer | STM32 |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SIG | A0 / PA0 |

## Working Principle

1. The potentiometer generates an analog voltage.
2. STM32 reads the voltage through its ADC.
3. The input neuron processes the signal.
4. Feature neurons generate spikes.
5. Spikes propagate to output neurons.
6. The output neurons determine the classification.
7. STDP updates synaptic weights based on spike timing.
8. Results are displayed through Serial Monitor.

## Observed Results

The supplied simulation log demonstrated:

- LOW pattern recognition
- MEDIUM pattern recognition
- HIGH pattern recognition
- Seven-neuron spike activity
- Synaptic weight changes during operation

Ten clearly reported classification test points matched their expected classes.

## Important Technical Note

The demonstrated version uses fixed ADC ranges to select feature pathways. Although STDP-based synaptic weight updates are demonstrated, fully autonomous classification based only on learned weights remains future work.

This is a software-based neuromorphic prototype, not a dedicated neuromorphic processor.

## Future Enhancements

- Fully weight-driven adaptive classification
- Multiple sensor inputs
- Increased neuron count
- Physical hardware validation
- Classification accuracy evaluation

## Applications

- Neuromorphic Computing
- Edge AI
- Robotics
- Intelligent Embedded Systems
- Brain-Inspired Signal Processing

## Author

Name: Sri Sujan VM

Department: Electronics and Communication Engineering

Institution: Easwari Engineering College
