This wiki is where we will track notes about power automate flows. Not so much _what_ changes we make -- those will be issues -- but, _why_ we make the changes we make. Importantly, this wiki will also serve as an instruction manual.

* The [README](https://github.com/brad-cannell/power_automate) will no longer contain much information -- just links to the wiki.

* The [Power Automate Flows project board](https://github.com/orgs/brad-cannell/projects/26/views/1). This is where we will track _specific changes_ we want to make to a flow. For example, "Figure out why all planner tasks say 'due in 7 days'.".

* The [Development Projects project board](https://github.com/orgs/brad-cannell/projects/25/views/1). All of the production flows will be listed on this board. The cards with the flow names on them will show us how the flows fit into the larger landscape of all development projects. Additionally, they will be categorized by working status. 

  * The cards (issues) on this board is where we should make notes about the flows purpose (i.e., the description on the Power Automate page for that flow), development notes, and relationships to other flows. 
  
    * Development notes are not _tasks_. They are the _why_, not the _what_.
    
    * Previously, this wiki contained pages that grouped together similar flow types (e.g., "My Planner Flows""). This caused us to have to maintain information about flows in as many as three different places -- the flow's page on the Microsoft Power Automate Website, the wiki, and the Development Projects project board. That's way more complicated than it needs to be. 

  * To view only the Power Automate flows, click in `Filter by keyword or by field` bar and type `label:"Power Automate"`. 

# TOC

* [Instructions](#instructions)
  * [Ideas for new flows](#ideas-for-new-flows)
  * [Creating flows](#creating-flows)
  * [Updating flows](#updating-flows)
  * [Deprecating flows](#deprecating-flows)
* [Why are we going to all of this trouble?](#why-are-we-going-to-all-of-this-trouble)

# Instructions

This section contains instructions for creating, updating, maintaining, and deprecating flows.

## Ideas for new flows

If you have an idea for a new flow, you should:

1. Add it to the `Ideas/Eventually/Maybe` column of the [Development Projects project board](https://github.com/orgs/brad-cannell/projects/25/views/1).
2. Add a basic description of what you want the flow to do and why, but don't add any specific tasks.

## Creating flows

When you are ready to start working on a flow:

1. Move the card to the `Active Development` column of the [Development Projects project board](https://github.com/orgs/brad-cannell/projects/25/views/1). Still don't add any specific tasks to this card. 
2. Create an issue in the [power_automate repo](https://github.com/brad-cannell/power_automate) titled `Create <flow name>`.
3. Link the card in the [Development Projects project board](https://github.com/orgs/brad-cannell/projects/25/views/1) to the issue in the [power_automate repo](https://github.com/brad-cannell/power_automate) using the `user/repository#number` syntax.
4. Create the flow and mark the issue from step 2 complete. When you mark it complete, it should be reflected in the card in the [Development Projects project board](https://github.com/orgs/brad-cannell/projects/25/views/1)
5. When the flow is running correctly, move the card to the `Maintenance` column of the [Development Projects project board](https://github.com/orgs/brad-cannell/projects/25/views/1).
6. Add the flow to the [Production flows](https://github.com/brad-cannell/power_automate/wiki/Production-flows) page of the wiki.

As you experiment and learn new things, make sure to add them to the appropriate section of this wiki. (add link when pages are created)

## Updating flows

If you want to update or repair a flow:

1. Move the card back to the `Active Development` column of the [Development Projects project board](https://github.com/orgs/brad-cannell/projects/25/views/1). Still don't add any specific tasks to this card. 
2. Create an issue in the [power_automate repo](https://github.com/brad-cannell/power_automate) titled `<change> <flow name>`.
3. Link the card in the [Development Projects project board](https://github.com/orgs/brad-cannell/projects/25/views/1) to the issue in the [power_automate repo](https://github.com/brad-cannell/power_automate) using the `user/repository#number` syntax.
4. Fix the flow and mark the issue from step 2 complete. When you mark it complete, it should be reflected in the card in the [Development Projects project board](https://github.com/orgs/brad-cannell/projects/25/views/1)
5. When the flow is running correctly, move the card to the `Maintenance` column of the [Development Projects project board](https://github.com/orgs/brad-cannell/projects/25/views/1).
6. Add any relevant notes about the flow to the [Production flows](https://github.com/brad-cannell/power_automate/wiki/Production-flows) page of the wiki.

As you experiment and learn new things, make sure to add them to the appropriate section of this wiki. (add link when pages are created)

## Deprecating flows

Sometimes, we no longer need flows or we replace them with a different flow. When that happens: 

1. Move the card back to the `Deprecated/Abandoned` column of the [Development Projects project board](https://github.com/orgs/brad-cannell/projects/25/views/1).
2. Move the flow to the `deprecated` section of the [Production flows](https://github.com/brad-cannell/power_automate/wiki/Production-flows) page of the wiki. Add a brief description of why it was deprecated and the lessons learned.

# Why are we going to all of this trouble?

Great question! I'm thinking that to myself as I'm typing this. And, I may later decide that this is way more complicated than it needs to be. However, here are the reasons I started down this path:

* Learning and using Power Automate is still new to me and I'm still making lots of mistakes/changes. 
* I need to be able to track those changes somehow. Power automate doesn't have a versioning system at all (that I'm aware of) and it doesn't have a very good system for commenting code.
* I could track these changes in the cards on the [Development Projects project board](https://github.com/orgs/brad-cannell/projects/25/views/1), but that would require me to use that board differently for power automate projects than all the other projects I'm tracking on that board. For example, I don't put specific changes I want to make to the [freqtables package](https://github.com/brad-cannell/freqtables) on that board.
* Additionally, I need a place where I can write down lessons learned. Because Power Automate uses action blocks instead of code like R, there isn't an obvious way to maintain development notes directly in Power Automate. For example, I have an R folder on my computer for keeping little tips and code snippets, and I can put them under version control. Power Automate doesn't really have anything like that built in. I'm hoping the system described above will work. I'm sure it will take some tweaking over time.