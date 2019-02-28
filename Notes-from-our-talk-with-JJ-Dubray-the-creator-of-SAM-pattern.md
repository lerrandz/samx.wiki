The current parts in SAMx that could use some changing:

# The enforced 1 to 1 relationship between Models and Actions (mutations in general)

The way actions talk to models right now is by proposing to specific models specific mutations. This sort of enforces a one to one relationship between actions and models, and also makes the action know too much about the model since it has to at least specify the name of the model and know which mutation to send to it.

On the other hand, to be in full compliance with the SAM pattern, ideally the action should only compute the mutation, i.e: retrieve the data by which we desire to mutate our models, and just send it as it is to the models.

Another link point that enforces the one to one relationship between actions and models is acceptors, since as of now, acceptors serve more or less like middlewares for models, or each model with his own middleware, whereas the acceptor concept should be where the computed mutations are massaged/transformed, and then propagated to the right model, plus the fact that we can have more than one acceptor, and that they are run in series for each mutation.

The one to one relationship between action and model is something that comes from the MVC paradigm, which we did not lose in SAMx, and to be in full compliance with SAM, we need a paradigm in this regard.

# Next Action Predicate

In an earlier version of SAMx, there was an easy way to define next action predicates, which are tied to state representations, and are triggered in parallel to state representation calculation, which has been deprecated in the current version.

What we would like to do is bring NAPs back, but also ensure that we can have both async NAPs and synchronous NAPs.

# Local state

Given the current SAM loop, we have faced issues with components that maintain local state, since local state did not quite fit into the loop.

JJ's suggestion was to have a smaller loop that helps manage the local state, that eventually uses an action from the global loop to route back to the global loop.

i.e: Local component states are going to be models in themselves, and are going to be mutated using actions, and are going to be consumed using state, and eventually submitting the state representation through an action to the global model.