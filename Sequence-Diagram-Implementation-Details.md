# Overview 

The nature of the sequence diagram and the interactions in UML, force us to introduce a new mechanism to build the GEF/GMF command chain. Normally a number of edit policies are installed in the edit parts, which contribute with command to the end result of the user action. Edit parts policies normally:
- It provides commands to the command chain.
- It modify the request to add additional information or constraint the original request attributes
- It validate the request, and if invalid, it forbbides  the execution of the command.
- Forward the request to the parent, children or to some other services, such as ElementTypes framework.

Normally all that is done in the edit policies getCommand() or any of its extended methods, based on th einformation carried inside the request. Assuming the target of the user action is one edit part and the action does not have any implication or dependency on other edit parts, it is a straight way to do it. And that it is the way it has been doing in all the diagrams in papyrus.

However, when any user action has dependencies or trigger actions in a number of other edit parts, this approach has been proved not optimal, and almost impossible to implement because of the number of things to consider in each of the edit policies, and because each policy it has very contextual information related to the host edit part and nothing else.

We realized that it is basically the root cause of the problem with all the attempts to implement sequence diagrams in papyrus and other GMF based applications. We start to talk and propose an alternative approach, instead of act in each of the edit policies to try to perform the user action, we strip off most of the edit policies that contribute to the command chain and delegate to a logical model, which provide the complete command chain for the user action. This allows us, for exemple to apply a layout to the whole diagram for some action, like making place for the a new element when that is created in the middle of the diagram, or nudging down all the elements in the diagram when we move a message...

With this approach we get a simplier, consistent implementation that allows us to provide a better user experience.

# The Logical Model


