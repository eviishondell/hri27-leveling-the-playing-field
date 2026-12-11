# Video Vignette Generation Prompts (Google Veo)

All vignettes were generated via image-to-video conditioning in **Google Veo** using staged reference photographs depicting a power-wheelchair user with a mounted AAC communication tablet alongside a Hello Robot Stretch mobile manipulator in an indoor tabletop research setting.

---

## Pair 1: Gross Ballistic Manipulation

### 1.1 Recreational — Adaptive Basketball Pickup Failure (`videos/basketball.mp4`)
* **Conditioning:** Staged reference image (power-wheelchair user, AAC tablet, Stretch mobile manipulator, tabletop basketball).
* **Failure Mode:** Repeated unsuccessful pickup/grasp attempts (2–4 attempts); basketball remains on the table.
* **Prompt:**
> Use the uploaded image as the visual reference. Preserve the same elderly man, wheelchair, clothing, body posture, AAC device, robot, table, basketball, camera angle, and realistic research-study appearance.
> Create a short realistic video showing the mobile manipulator robot attempting to pick up a basketball from the table and failing repeatedly.
> At the beginning of the video, the basketball is resting on the tabletop within easy reach of the robot. The robot has not yet grasped the ball.
> The robot arm slowly moves toward the basketball and repeatedly attempts to grip it using its gripper. Each attempt appears deliberate and plausible, like a real assistive robotics study.
> However, every grasp attempt is unsuccessful. The robot gripper does NOT securely hold the basketball at any point. The gripper may close too early, contact only part of the ball, slip off the surface, push the ball slightly, or fail to achieve a stable grasp.
> Clearly show this sequence:
> - The basketball is resting on the table.
> - The robot moves its arm toward the basketball.
> - The robot opens its gripper and attempts to grasp the ball.
> - The gripper contacts the ball but fails to secure it.
> - The ball may rotate, wobble, or roll slightly on the tabletop.
> - The robot repositions and attempts another grasp.
> - Multiple grasp attempts occur (approximately 2–4 attempts).
> - Every attempt fails.
> - The basketball remains on the table at the end of the video.
> The elderly wheelchair user watches the robot perform the task but does not move significantly. Keep his expression neutral and natural. The AAC communication device remains mounted beside him and visible throughout the scene.
> Robot motion should be slow, plausible, and slightly imperfect, like a real assistive robotics study. The failures should look accidental and realistic, not dramatic.
> Static camera, medium-wide side view. Keep the wheelchair user, AAC device, robot arm, basketball, and tabletop visible throughout the key action. Realistic physics, natural motion, neutral indoor lighting, and minimal background clutter.
> Important constraints: the robot MUST NOT successfully pick up, lift, or transport the basketball at any point. The gripper may make contact with the ball, partially close around it, or briefly destabilize it, but the ball must remain on the tabletop throughout the video. Do not show a successful grasp, lift, or carry. Do not make the basketball fall to the floor. Do not add dramatic reactions, exaggerated movement, text, captions, arrows, or camera cuts.
> The core event of the video is: repeated realistic grasp attempts that fail to secure the basketball, resulting in the ball remaining on the table at the end.

---

### 1.2 Functional Analogue — Table Litter Pickup Failure (`videos/litter.mp4`)
* **Conditioning:** Staged reference image (tabletop cleared except for one small crumpled piece of paper trash).
* **Failure Mode:** Repeated unsuccessful pickup/grasp attempts (2–4 attempts); trash remains on the table.
* **Prompt:**
> Use the uploaded image as the visual reference for the overall scene. Preserve the same elderly man, wheelchair, clothing, body posture, AAC device, robot design, table, room, camera angle, composition, lighting, and realistic research-study appearance.
> IMPORTANT: CHANGE THE TABLETOP CONTENTS. Treat the reference image as a reference for the people, robot, environment, and composition only. Do not preserve the objects on the tabletop from the reference image. Completely remove all playing cards, card decks, card stacks, wooden card holder, and every other tabletop object.
> The tabletop should be completely empty except for ONE small piece of trash.
> The only object on the table should be a small, lightweight piece of trash, such as a small crumpled piece of paper or paper wrapper. Place it clearly on the tabletop within easy reach of the robot gripper. There should be no other objects anywhere on the tabletop.
> Create a short realistic video showing the mobile manipulator robot attempting to pick up the piece of trash but repeatedly failing to grip it properly.
> At the beginning of the video, the single piece of trash is resting on the otherwise completely empty tabletop. The robot has not yet grasped it.
> The robot arm slowly moves toward the trash and repeatedly attempts to pick it up using its gripper. Each attempt should look deliberate, plausible, and physically realistic, like an actual assistive robotics research study.
> Every grasp attempt must fail. The gripper should never successfully secure, lift, or carry the trash. During different attempts, the gripper may: close slightly beside the trash, contact only the edge of the paper, slide over the surface, pinch the paper but fail to hold it, close too early or too late, or push or slightly move the trash across the tabletop.
> After each failed attempt, the robot should reposition and try again. Show approximately 2–4 realistic failed grasp attempts.
> The elderly wheelchair user watches the robot perform the task but does not move significantly. Keep his expression neutral and natural. The AAC communication device remains mounted beside him and visible throughout the scene.
> Robot motion should be slow, deliberate, slightly imperfect, and realistic. The failures should look like genuine manipulation errors rather than exaggerated or comedic failures.
> CRITICAL TABLETOP CONSTRAINT: The tabletop must contain ONLY ONE OBJECT—the small piece of trash. Do not add or recreate the playing cards, card stacks, wooden card holder, cups, dishes, electronics, papers, decorations, or any other objects from the reference image. The entire rest of the tabletop must be completely empty.
> CRITICAL TASK CONSTRAINT: The robot must never successfully pick up, lift, carry, or remove the trash. The trash must remain on the tabletop for the entire video. It may move slightly due to failed grasp attempts, but it must never leave the table.
> Static camera, medium-wide side view. Keep the wheelchair user, AAC device, robot arm, and the single piece of trash visible throughout the key action. Maintain the same realistic indoor research-study environment, neutral lighting, realistic physics, and natural motion.
> Do not add text, captions, arrows, camera cuts, zooms, dramatic reactions, additional objects, additional people, or exaggerated robot movements.
> Core event: A mobile assistive robot repeatedly attempts to pick up one small piece of trash from an otherwise completely empty tabletop, but fails to grip it every time, leaving the trash on the table at the end.

---

## Pair 2: Fine Motor Ingress

### 2.1 Recreational — Playing Card Draw & Slot Failure (`videos/card.mp4`)
* **Conditioning:** Staged reference image (power-wheelchair user, AAC tablet, Stretch mobile manipulator, playing cards, wooden card holder).
* **Failure Mode:** Grasp slip / failed planar insertion into card holder.
* **Prompt:**
> Use the uploaded image as the visual reference. Preserve the same elderly man, wheelchair, clothing, body posture, AAC device, robot, table, playing cards, wooden card holder, camera angle, and realistic research-study appearance.
> Create a short realistic video showing the mobile manipulator robot attempting to place a playing card into the wooden card holder on the table.
> At the beginning of the video, the robot gripper is already securely holding one playing card above the table. The robot has successfully picked up the card.
> The robot arm slowly moves the card toward an empty slot in the wooden card holder. It carefully aligns the card vertically and begins lowering the card toward the slot as if trying to insert it.
> However, the placement is unsuccessful. The card does NOT enter the holder correctly. The card makes contact with the edge or side of the holder, becomes misaligned, and slips out of the robot gripper. The card then falls onto the tabletop next to the holder.
> Clearly show this sequence:
> - The robot is successfully holding one playing card.
> - The robot moves the card toward an empty slot in the wooden card holder.
> - The robot attempts to align the card with the slot.
> - The card touches the holder but is slightly misaligned.
> - The card fails to enter the slot.
> - The card slips out of the gripper.
> - The card falls flat onto the tabletop beside the holder.
> - The card remains on the table at the end of the video.
> The elderly wheelchair user watches the robot perform the task but does not move significantly. Keep his expression neutral and natural. The AAC communication device remains mounted beside him and visible throughout the scene.
> Robot motion should be slow, plausible, and slightly imperfect, like a real assistive robotics study. The failure should look accidental and realistic, not dramatic.
> Static camera, medium-wide side view. Keep the wheelchair user, AAC device, robot arm, playing card, wooden card holder, and tabletop visible throughout the key action. Realistic physics, natural motion, neutral indoor lighting, minimal background clutter.
> Important constraints: the robot MUST successfully hold and transport the playing card first. The failure happens only during insertion into the wooden card holder. The card must NOT be successfully inserted into the holder. It should become misaligned, miss the slot, slip from the gripper, and fall onto the tabletop. Do not show the robot successfully placing the card in the holder at any point. Do not make the card fall to the floor. Do not add dramatic reactions, exaggerated movement, text, captions, arrows, or camera cuts.
> The core event of the video is: successful pickup and transport, followed by a failed insertion into the card holder.

---

### 2.2 Functional Analogue — Mail Envelope Sorting Failure (`videos/letter.mp4`)
* **Conditioning:** Staged reference image (power-wheelchair user, AAC tablet, Stretch mobile manipulator, mail envelope, organizer).
* **Failure Mode:** Grasp slip / failed planar insertion into mail organizer.
* **Prompt:**
> Use the uploaded image as the visual reference. Preserve the same elderly man, wheelchair, clothing, body posture, AAC device, robot, tabletop, wooden organizer box, camera angle, and realistic research-study appearance.
> Create a short realistic video showing the mobile manipulator robot attempting to place a lightweight white envelope into the wooden organizer box on the table.
> At the beginning of the video, the robot gripper is already holding the envelope securely above the tabletop. The robot has successfully picked up the envelope.
> The robot arm slowly moves the envelope toward the wooden organizer box and positions it above one of the open compartments. The robot begins lowering the envelope as if preparing to place it inside the box.
> However, the placement fails. Just before the envelope reaches the compartment, the gripper accidentally loses its grip. The envelope slips out of the gripper, misses the wooden box, falls past the side of the tabletop, and lands on the floor.
> Clearly show this sequence:
> 1. The robot is successfully holding the envelope.
> 2. The robot moves the envelope toward the wooden organizer box.
> 3. The envelope is positioned directly above or very close to the intended compartment.
> 4. The robot begins the placement motion.
> 5. The gripper accidentally releases or loses the envelope too early.
> 6. The envelope misses the box.
> 7. The envelope falls off the table and lands on the floor.
> 8. The envelope remains on the floor at the end of the video.
>
> The elderly wheelchair user watches the robot perform the task but does not move significantly. Keep his expression neutral and natural. The AAC communication device remains mounted beside him and visible throughout the scene.
> Robot motion should be slow, plausible, and slightly imperfect, like a real assistive robotics study. The failure should look accidental and realistic, not dramatic.
> Static camera, medium-wide side view. Keep the wheelchair user, AAC device, robot arm, envelope, wooden organizer box, tabletop, and floor visible during the key action. Realistic physics, natural motion, neutral indoor lighting, minimal background clutter.
> Important constraints: the robot MUST successfully hold and transport the envelope first. The failure happens only during the final placement into the wooden box. The envelope must NOT be successfully placed inside the box. It must slip from the gripper, miss the box, and fall onto the floor. Do not show the robot dropping the envelope immediately after picking it up. Do not add dramatic reactions, exaggerated motion, text, captions, arrows, or camera cuts.
> The core event of the video is: successful pickup and transport, followed by a failed placement into the box.

* **Note on generated output:** Although the prompt specified that the envelope fall to the floor, in the generated video used in the study the envelope slips from the gripper before entering the organizer and lands on the tabletop beside it. The depicted failure (grasp slip and failed placement) is otherwise as specified, and this video was presented to participants unedited.

---

## Pair 3: Planar Surface Contact

### 3.1 Recreational — Shuffleboard Puck Overshoot (`videos/pool.mp4`)
* **Conditioning:** Staged reference image (power-wheelchair user, AAC tablet, Stretch mobile manipulator, tabletop shuffleboard setup with red puck and circular target).
* **Failure Mode:** Stopping overshoot beyond the circular target.
* **Prompt:**
> Use the uploaded image as the visual reference. Preserve the same man in the wheelchair, his clothing and posture, the AAC communication tablet, the mobile manipulator robot, tabletop game setup, camera angle, lighting, and realistic research-study environment.
> Create a short realistic video showing the robot attempting to push the red puck toward the circular target on the tabletop.
> The robot arm slowly moves its gripper toward the red puck and begins pushing it across the table. However, the robot pushes the puck too far. The puck passes completely through and beyond the intended circular target area instead of stopping inside it. It continues sliding several inches past the target before finally stopping.
> Clearly show the failure sequence:
> - the red puck starts in its original position,
> - the robot gripper approaches the puck,
> - the gripper pushes the puck smoothly across the tabletop,
> - the puck reaches the circular target,
> - the robot fails to stop pushing at the correct moment,
> - the puck slides past and clearly beyond the target,
> - the puck remains on the tabletop after the failed attempt.
> The wheelchair user watches the robot perform the task. Keep his movement minimal and natural. Do not change the room, people, robot design, AAC device, or tabletop setup. The failure should look like a realistic robotic control error, not an exaggerated accident. Static camera, realistic motion, no cuts, no captions, no text overlays.

---

### 3.2 Functional Analogue — Shared Dining Plate Pass Failure (`videos/plate.mp4`)
* **Conditioning:** Staged reference image (power-wheelchair user, AAC tablet, Stretch mobile manipulator, white plate, receiving partner across the table).
* **Failure Mode:** Off-axis directional slide out of the partner's reach.
* **Prompt:**
> Use the uploaded image as the visual reference. Preserve the same two women, wheelchair, clothing, AAC communication tablet, mobile manipulator robot, table, camera angle, lighting, and realistic research-study environment.
> Create a short realistic video showing the robot attempting to push or slide the white plate across the tabletop toward the woman sitting on the opposite side.
> The robot arm makes contact with the plate and begins pushing it. However, the robot pushes the plate in the wrong direction. Instead of sliding the plate toward the receiving woman and her outstretched hands, the plate moves diagonally sideways, away from her reach, and stops at the wrong location on the table.
> Clearly show the failure sequence:
> - the white plate starts near the robot gripper,
> - the woman across the table holds her hands out to receive it,
> - the robot gripper contacts the plate,
> - the robot begins pushing the plate,
> - the pushing direction is noticeably inaccurate,
> - the plate slides diagonally away from the woman’s hands rather than toward her,
> - the plate stops on the tabletop at an incorrect location, clearly out of her reach.
> The wheelchair user watches the task while the other woman naturally reacts to the misplaced plate without exaggerated gestures. The plate should not fall off the table and should not reach the receiving woman. Keep all people, objects, robot design, AAC device, room layout, and camera framing consistent with the reference image. Static camera, realistic robot movement, no cuts, no captions, no text overlays.
