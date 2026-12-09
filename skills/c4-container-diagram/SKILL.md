---
name: c4-container-diagram
description: Rules for drawing a C4 container diagram as a draw.io file, with a fixed shape for each kind of element. Use when drawing the containers of one software system, such as its apps, services, and data stores, together with the people and external systems around it.
---

# c4-container-diagram

Draw the diagram as draw.io XML under the following rules, and leave it open in draw.io for the user to check.

## Workflow

1. Check that the draw.io desktop app and its CLI are installed, and stop and tell the user when they are not.
2. Read the codebase and list its containers, the people who use or run them, and the Software Systems outside the scope that they call.
3. Write the diagram to `<system>-container.drawio`, in the folder the user names or else in the working directory.
4. Export it to a temporary PNG with the CLI, look at the PNG, and fix overlapping labels and crossing relationships until the diagram reads cleanly.
5. Delete the PNG and open the `.drawio` file in draw.io with `open`.

- The diagram is done when the `.drawio` file is saved and open in draw.io.

## Rules

1. Draw one software system per diagram, as a boundary that holds its containers.
2. Draw a container for each unit that runs or stores data on its own, such as an app, a worker, a CLI, a database, a bucket, or a folder of files.
3. Draw a container even when another company hosts it, such as a bucket in a cloud service, as long as the system owns it.
4. Draw only the people and Software Systems outside the scope that connect directly to a container, such as a user who opens an app or runs a CLI, or an API that a container calls.
5. Name a person by role, such as `User`, never by a personal name.
6. Leave out where a container runs, such as a laptop or a cloud region, because that belongs to a deployment diagram.
7. Draw a tool that only copies data from one container to another as a relationship in the direction the data moves, not as a container.
8. Give each element the shape that the [Shapes](#shapes) table assigns to it.
9. Label each container with its name, its type and technology, and a description of one short sentence, and each Software System outside the scope with its name, its type, and a description.
10. Label each relationship with a verb phrase and its technology.
11. Place the data stores in the bottom row, below the containers that read or write them.
12. Give the diagram a title.

## Shapes

| Element | Shape |
| --- | --- |
| Person | `shape=actor;verticalLabelPosition=bottom;verticalAlign=top;html=1;` |
| Software System in scope | `rounded=1;arcSize=2;container=1;fillColor=none;align=left;verticalAlign=bottom;spacingLeft=8;html=1;` |
| Software System outside the scope | `rounded=1;arcSize=6;whiteSpace=wrap;html=1;` |
| Container: Client-side web application | `shape=mxgraph.c4.webBrowserContainer2;whiteSpace=wrap;html=1;` |
| Container: Server-side web application | `shape=process;size=0.06;whiteSpace=wrap;html=1;` |
| Container: Serverless function | `rounded=1;arcSize=6;whiteSpace=wrap;html=1;` |
| Container: Server-side console application | `rounded=1;arcSize=6;whiteSpace=wrap;html=1;` |
| Container: Database | `shape=datastore;whiteSpace=wrap;html=1;` |
| Container: Blob or content store | `shape=datastore;whiteSpace=wrap;html=1;` |
| Container: File system | `shape=datastore;whiteSpace=wrap;html=1;` |
| Relationship | `dashed=1;endArrow=block;endFill=1;endSize=8;html=1;` |

Add one color set to every style:

| Element | Color |
| --- | --- |
| Person and container | `fillColor=#ffffff;strokeColor=#1168BD;fontColor=#1168BD;` |
| Software System in scope | `strokeColor=#1168BD;fontColor=#1168BD;` |
| Software System outside the scope | `fillColor=#ffffff;strokeColor=#6B6B6B;fontColor=#6B6B6B;` |
| Relationship | `strokeColor=#555555;fontColor=#333333;` |


## Labels

An element's label holds three lines:

```html
<b>Screener</b><br><font style="font-size:10px">[Container: React]</font><br><br>Lists stocks and charts one.
```

- Write the type as `Container: <technology>`, `Software System`, or `Person`.
- Write the main technology as the technology, such as a language, framework, platform, or product: `JavaScript and Angular`, `Cloudflare Workers`, or `MySQL Database Schema`.
- Write a data store's technology as its product, such as `Cloudflare R2`, not as its file format.
- Write the label of a person and of the boundary as the name and the type only, such as `[Person]` or `[Software System]`.

A relationship's label holds two lines:

```html
Reads stocks from<br><font style="font-size:10px">[JSON/HTTPS]</font>
```

## Title

- Place the title below the boundary, on the left, as `Container diagram for <system>`.
