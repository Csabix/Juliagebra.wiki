# Rendered Nodes

Rendered Nodes for the system to utilize them need to be setup with a trio of classes inherited from **RenderedPlan** - **RenderedDependent** - **Renderer**.

## RenderedPlan

Subclass of **ObservedPlan**.

## RenderedDependent

Subclass of **Observed**.

## Renderer

Subclass of **Observer{T}** where T is a subclass of **RenderedDependet**.

### Addition

Let's look at this example:

<img width="1369" height="742" alt="DependencyGraph05" src="https://github.com/user-attachments/assets/da42fb6b-01cf-4eca-bae5-fbcd3953e0c1" />

The above picture shows the callstack frame-by-frame when addition happens to the Dependency graph for functions ```added!``` and ```addedAll!```

```added!``` is basically called, so that the Renderer knows how to assign a RenderedDependent to itself, maybe give it some view into a big buffer.

```addedAll!``` exists, so that the Renderer knows when no more RenderedDependents are assigned to it, so it can prepare itself for Rendering.

### Syncing

Syncing works the same way as it does for Observed - Observers.

## Trio defining

Define ```Plan2Observer```, so that the system knows which Observer to assign to a Dependent created from a Plan.

Define ```Plan2Dependent```, so that the system knows what Dependent to create from what Plan.

### Building Dependents

Building of normal Dependents from Plans happens like this:

```Julia
function buildFromPlan!(plan::PlanDNA,graph::DependentGraphDNA)
    dependent = Plan2Dependent(plan)
    
    add!!(graph,dependent)
    _Plan_(plan)._dependent = dependent

    return dependent
end
```

So the Dependent is created, then assigned to a Dependency Graph.

## Building Observer - Observed pairs

Building of Observer - Observed pairs from Plans happens like this:

```Julia
function buildFromPlan!(plan::ObservedPlanDNA,graph::DependentGraphDNA,builder::ObserverBuilderDNA)
    observer = Plan2Observer(builder,plan)
    observed = Plan2Dependent(plan) 

    add!!(observer,observed)
    add!!(graph,observed)
    _Plan_(plan)._dependent = observed

    return (observer,observed)
end
```

As we can see, first an Observed is created, or asked for depending on what an ObserverBuilder gives us. Then an Observed is created. After That the Observed is assigned to the Observer, then to the Dependency graph.






