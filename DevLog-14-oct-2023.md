today I've finished some basic multiplayer movement, saving position when user closes browser, and restoring it. Basic viewing of movement another players.

Also today I've started deployment process, with configuring dockerfile. This is enough for now, because I had to know hot to do it generally. Later on, I watched some tutorial videos for basic docker image creation and dockerfile. I already had a docker-compose file for my development flow, so db installing didn't bothered me. Chat GPT suggested some further steps and some of them got me thinking, because I haven't done it yet. These tasks:

* creating image on hub. I will try to use dockerhub, but in most cases tutorials have some instructions to work with aws. I know that this is general approach, but I kinda scared by aws. Also I might have some not payed bills there.

* configuring nginx and reverse proxy. These are new to me. My app should be accessible without specifying any port, and chat gpt suggested to configure those things, and this should be verified and treated properly.

* with all said above, I still haven't fixed my "monorepo" issue with shared folder.

My previous experience with nx workspaces made me very clumsy configuring new monorepo using yarn workspaces. I might spoil couple of things, making my shared folder, which cant be simply used for now. I wasted a lot of time on configuring typescript on shared folder, but when I finished, still errors are happen and I haven't figured out why for now.

But its an urgent task, the whole point of monorepo is to make shared folders. Saying that, some creative work is still in background process in my head.

I think about visuals, sound effects and level design. Now i have a good maps development process with Tiled and hot reload, but I've failed with another task.

From beginning I couldn't decide what my user authorization flow would be. I was sure about google account authorization, maybe later I could add some other methods, but its sufficient for start. 

Fun part begins. And I was thinking that I could have some react-based hook or something for authorization, and the only thing for that to happen was to wire up somehow my excalibur js project with react app. In theory its possible, but I couldn't complete it on practice. 