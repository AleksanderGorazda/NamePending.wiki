This page is created as an instruction as to how quickly as easily add new weapon to NamePending.

# check kiwicoder discord (animation rigging, pinned comment)

1. Add your model to your scene and scale it properly
2. Create a WeaponObject and add to it all required components (weapon model, RaycastWeapon script)
3. Adjust everything inside RaycastWeapon script
4. Move WeaponObject to correct pivot point
5. Create animation cycle with different animation clips
6. Create a WeaponSlot that fits with new animation (Remember that WeaponSlot Position can be modified only when the game isn't running)
7. Set transform of pivot and hands during animation
8. Set all animations correctly (if you're having problems try to set animation in preview, copy the values and the paste them in record)
