### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true
### @hideDone true
### @flyoutOnly 0
### @explicitHints 0
### @diffs true

# Template Tutorial

## Code Your Project
Move and build with an ``||agent:agent||`` or ``||blocks:block||`` code.
```python
def on_on_chat():
    pass
player.on_chat("run", on_on_chat)
```


```ghost
def on_on_chat2(num1, num2):
    playerGround = positions.ground_position(player.position())
    firstPosition = pos(0, 0, 0)
    player.teleport(pos(0, 0, 0))
    myPosition = player.position()
    newPosition = positions.add(pos(0, 0, 0), pos(0, 0, 0))
    myPosition.get_value(Axis.X)
    player.say(agent.get_orientation())
    blocks.place(GRASS, pos(0, 0, 0))
    blockType = blocks.block_by_name("IRON_SHOVEL")
    blocks.fill(GRASS,
        pos_local(0, 0, 0),
        world(0, 0, 0),
        FillOperation.REPLACE)
    blocks.fill(GRASS,
        agent.get_position(),
        positions.add(randpos(pos(0, 0, 0), pos(0, 0, 0)), pos(0, 0, 0)),
        FillOperation.REPLACE)
    agent.teleport_to_player()
    agent.teleport(pos(0, 0, 0), WEST)
    count = agent.get_item_count(1)
    agent.set_assist(PLACE_ON_MOVE, False)
    agent.move(FORWARD, 1)
    agent.place(FORWARD)
    agent.interact(FORWARD)
    agent.destroy(FORWARD)
    agent.till(FORWARD)
    agent.collect_all()
    agent.collect(IRON_SHOVEL)
    player.say(agent.inspect_block(FORWARD))
    agent.set_slot(1)
    agent.set_item(GRASS, 1, 1)
    player.say(agent.get_item_detail(1))
    for index in range(5):
        pass
    while True:
        break
    agent.turn(LEFT_TURN)
    agent.turn_left()
    agent.turn_right()
    x = randint(1, 100)
    y = randint(1, 100)
    if not (x == 5) or y != 5 and x > 50:
        pass
    loops.pause(100)
    if agent.detect(AgentDetection.BLOCK, FORWARD):
        pass
    if agent.detect(AgentDetection.BLOCK, FORWARD) and (not (agent.detect(AgentDetection.BLOCK, FORWARD)) or agent.detect(AgentDetection.BLOCK, FORWARD)):
        pass
    else:
        pass
player.on_chat("xyzabcdef", on_on_chat2)
```
