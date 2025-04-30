Every object in Super Mario 64 has usually has a Behavior and a Model

![image](https://github.com/user-attachments/assets/516469f7-bd62-4cc7-bd05-683a71eea3bd)

For example, this Goomba has the Model of Goomba, so it looks like a Goomba, and the Bhv of a Goomba, so it acts like a Goomba.

So... all the boxes in the game have a setting that controls what it spawns, which we can change to spawn anything we want out of boxes

![image](https://github.com/user-attachments/assets/821ebc9b-9716-483e-a00d-66793960dd5b)

![image](https://github.com/user-attachments/assets/ee9fbde9-d5fb-482c-ae04-c7a35a6f92cb)

And, if we want to spawn even more objects, just right click Object Action and Edit the hotkeys

![image](https://github.com/user-attachments/assets/d268b438-7a6a-443d-8146-4e057b4a2a29)

Make a hotkey that sets the value to 4, which is the box's opening action value

You can optionally bind Toggle Freeze to the same key (with deactivate on release checked) to spawn objects a bit faster.

![image](https://github.com/user-attachments/assets/babae54e-dbbd-47a2-a1f7-589a8dc2a1b1)

![image](https://github.com/user-attachments/assets/906ddf95-0e5f-4867-aa26-812e574cfc38)

When you're done, don't forget to click apply

Make the next hotkey, and make it set the value to 4.

![image](https://github.com/user-attachments/assets/8c2db47d-2b88-4c51-9acb-383a98475dd0)

Then click apply

And you should be done, just click OK to close the hotkey window.

Once you hold down your hotkey, you should see a bunch of your objects spawn

![image](https://github.com/user-attachments/assets/f26e6a3c-965e-4a56-8cf1-03c7df52b51c)

Sometimes, your object will not look like what you expect it to

![image](https://github.com/user-attachments/assets/c3016a4c-e5da-46b6-8640-32569d6bebfa)

This is normal, it's just how Super Mario 64 works, and there's nothing I know that can fix it, but I don't mind it anyways

Or maybe holding down the hotkey you made effects other objects, this is also normal

![image](https://github.com/user-attachments/assets/deefcaba-230d-4002-972f-ad3e67945b08)

If sometimes the Bhv you chose won't work properly, or just won't spawn at all, then try a different one

![image](https://github.com/user-attachments/assets/e84cc63c-502f-43fe-9209-9b428b2a678e)

For example, pushable metal boxes float upwards indefinitely for some reason
> when spawning hoot, you need to touch their hitbox, which is pretty small

The box models and behaviors will change back to normal per server leave/join, so you will need to change them back (personally I make hotkeys that set the box models and bhv to presets)

# Flooding

Spawn an initialize changing water level bhv (it's supposed to be invisible but i like to give it a model)

![image](https://github.com/user-attachments/assets/aa09c217-e864-4e08-83a3-23383e22631e)

This is required to make the next object work

Now, spawn a water diamond and touch it

![image](https://github.com/user-attachments/assets/0b5a40a5-f79d-422d-9721-cde251aee9bf)

This will make the water rise or lower to wherever you spawned the diamond

![image](https://github.com/user-attachments/assets/bfe465e5-18cb-45d6-99df-46cb2fbaf8fe)

If a level has multiple water levels, it only changes one of them

![image](https://github.com/user-attachments/assets/aa1fb4db-60f8-44ff-acf9-de023f6432fb)





