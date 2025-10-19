# Getting started
1. In Assets/Characters, copy the _Template character folder
1. Rename the new folder (NAME) where NAME is the name of the character


# Create a new character sprite sheet
1. Rename the sprite file (Char_NAME)
1. Edit the frames
1. Go to sprite editor in inspector
1. Do slice/by size/pixel size 64x64/keep empty rects/pivot bottom/save
1. Rename the sprite library file (Char_NAME)
1. Go to sprite library editor in inspector
1. For each animation, drag in each sprite from your new sheet over each override slot, making sure the numbers match the ones on the left

# Create a new character template
1. Rename the character template file (Char_NAME)
1. Select the file and set the desired character stats in the inspector

# Create a new overworld character object
1. Rename the overworld character file (Char_NAME)
1. Open the prefab
1. Select the root
1. In the inspector, under the controller script, set the character template to the one you created in the second section
1. Select the sprite
1. In the inspector, under the sprite library component, set sprite library asset to the one you created in the first section

Now you can place the new character prefab anywhere in the overworld!