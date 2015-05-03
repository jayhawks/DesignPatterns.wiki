## Purpose

The Abstract Factory Pattern is a factory that produces factories.  The pattern encapsulates groups of individual factories and provides access via an interface without exposing or specifying their concrete classes.

## Class Diagram

## Steps

Assumptions:
* We use two types of factories for our example, TwoWheel vehicles and FourWheel vehicles.

1. Create an interface for two wheel vehicles
2. Create an interface for four wheel vehicles
3. Implement the proper interface for each concrete class
4. Create an AbstractFactory class to get a factory for TwoWheel and FourWheel vehicles
5. Create Factory classes that extend the AbstractFactory class that create and return the proper type based on input.
6. Create FactoryProducer class that returns the proper Factory type based on input.