# Unity 2D Platformer -- Step-by-Step Development Guide

A practical guide to building a simple 2D platformer in Unity. This
project can be reused for self-learning, workshops, classroom
demonstrations and course exercises.

## Project details

-   **Unity version:** Unity 6.3 LTS
-   **Template:** Universal 2D
-   **Example project name:** `Unity_2D_Platformer`
-   **Scene:** `01_2D_Basics`

## 1. Create the project

1.  Open Unity Hub and create a project using the **Universal 2D**
    template.
2.  Name it `Unity_2D_Platformer`.
3.  In `Assets`, create a folder named `Scenes`.
4.  Save the scene as `01_2D_Basics`.

## 2. Understand the Unity Editor

-   **Hierarchy:** lists GameObjects in the current scene.
-   **Scene:** workspace for arranging objects.
-   **Game:** displays the camera output.
-   **Inspector:** displays and edits the selected object's properties
    and components.
-   **Project:** contains scripts, scenes, animations, prefabs and other
    assets.

## 3. Create the 2D GameObjects

Using **GameObject → 2D Object → Sprites**, create: - `Player` --
Circle - `Coin` -- Circle - `Obstacle` -- Square - `Ground` -- Square -
`Platform_01`, `Platform_02`, `Platform_03` -- Square - `Background` --
Square

Set the Background Sprite Renderer **Order in Layer** to `-10` so it
renders behind the other objects.

## 4. Arrange the environment

The following are starting Transform values. Adjust them if your camera
framing differs.

  Object        Position (X, Y, Z)   Scale (X, Y, Z)
  ------------- -------------------- -----------------
  Background    (0, 0, 0)            (20, 12, 1)
  Ground        (0, -4, 0)           (18, 1, 1)
  Player        (-6, -2.5, 0)        (1, 1, 1)
  Platform_01   (-3, -1, 0)          (4, 0.5, 1)
  Platform_02   (2, 1, 0)            (4, 0.5, 1)
  Platform_03   (6, 3, 0)            (3, 0.5, 1)
  Obstacle      (4, -3.5, 0)         (1, 1, 1)
  Coin          (-3, 0, 0)           (0.5, 0.5, 1)


## 4.1 Space-theme colour palette

Use the following colour palette for the scene elements. These colours match the space-themed Unity demo.

| Scene element | Colour | Hex code |
|---|---|---|
| Background | Deep space navy | `#101A3A` |
| Player | Bright space blue | `#0783E8` |
| Platforms | Muted blue | `#536D9B` |
| Coins | Orange | `#E8790B` |
| Obstacle | Coral orange | `#E76F51` |
| Ground grass | Fresh green | `#78C900` |
| Ground soil | Dark earthy brown | `#6B321E` |

### Applying colours in Unity

1. Select the GameObject in the Hierarchy.
2. In the Inspector, locate **Sprite Renderer → Color**.
3. Click the colour swatch and enter the required hex code.

**Ground texture note:** If using a `GroundVisual` child for the grass/soil texture, keep its Sprite Renderer colour white (`#FFFFFF`) to preserve the original texture colours. Do not change the Ground object's Transform or BoxCollider2D.


## 5. Add platform and obstacle colliders

Add a `BoxCollider2D` component to Ground, all three platforms and
Obstacle.

## 6. Configure Player physics

Select `Player` and add `Rigidbody2D` and `CircleCollider2D`.

Configure `Rigidbody2D`: - Body Type: `Dynamic` - Gravity Scale: `1` -
Constraints → Freeze Rotation Z: enabled

Test that the Player falls and lands on the Ground or a platform.

## 7. Create and assign the Ground layer

1.  Open the **Layer** dropdown in the Inspector and choose **Add
    Layer**.
2.  Create a layer named `Ground`.
3.  Assign it to `Ground`, `Platform_01`, `Platform_02` and
    `Platform_03`.
4.  Assign `Obstacle` to `Ground` too if the Player should be able to
    stand and jump on it.

## 8. Create GroundCheck

1.  Right-click `Player` in the Hierarchy and choose **Create Empty**.
2.  Rename the child `GroundCheck`.
3.  Set its **local position** to X `0`, Y `-0.5`, Z `0`.

**Troubleshooting:** If ground detection stays `False`, check that
GroundCheck is positioned just below the Player. During testing, an
incorrect local position of X `6`, Y `-2.66` caused the issue. Setting
it to `(0, -0.5, 0)` fixed ground detection and jumping.

## 9. Configure Active Input Handling

The movement script uses the legacy Input Manager API (`Input.GetAxis`
and `Input.GetKeyDown`).

If Unity reports an input handling exception: 1. Stop Play mode. 2. Open
**Edit → Project Settings → Player**. 3. Under **Other Settings →
Configuration**, set **Active Input Handling** to `Both`. 4. Restart
Unity if prompted.

## 10. Create PlayerMovement.cs

Create `Assets/Scripts/PlayerMovement.cs`:

``` csharp
using UnityEngine;

public class PlayerMovement : MonoBehaviour
{
    public float moveSpeed = 5f;
    public float jumpForce = 8f;

    public Transform groundCheck;
    public LayerMask groundLayer;

    private Rigidbody2D rb;
    private bool isGrounded;

    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    void Update()
    {
        float moveX = Input.GetAxis("Horizontal");

        transform.Translate(
            Vector2.right * moveX * moveSpeed * Time.deltaTime
        );

        isGrounded = Physics2D.OverlapCircle(
            groundCheck.position,
            0.2f,
            groundLayer
        );

        if (Input.GetKeyDown(KeyCode.Space) && isGrounded)
        {
            rb.linearVelocity = new Vector2(
                rb.linearVelocity.x,
                jumpForce
            );
        }
    }
}
```

Attach the script to `Player` and configure: - Move Speed: `5` - Jump
Force: `8` - Ground Check: drag the `GroundCheck` child Transform into
the field. - Ground Layer: select `Ground`.

Unity 6 supports `Rigidbody2D.linearVelocity`, used here for jump
velocity.

## 11. Test movement and jumping

-   `A` / `D` or Left / Right Arrow: move left and right.
-   `Space`: jump when GroundCheck detects a collider on the Ground
    layer.

If jumping does not work, check the GroundCheck reference, Ground Layer
assignment and GroundCheck local position. For temporary diagnosis, add
this after the `OverlapCircle` call:

``` csharp
Debug.Log("Grounded: " + isGrounded);
```

When standing on a surface assigned to the Ground layer, the Console
should report `Grounded: True`. Remove the diagnostic log after testing.

## 12. Create Player animation clips

The project currently has three simple animation clips. These clips
animate the Player's Transform properties. The Animator Controller and
automatic transitions are a later exercise and have not yet been
completed.

Create a folder named `Assets/Animations` if it does not already exist.

### 12.1 Player_Idle

1.  Stop Play mode and select `Player`.
2.  Open **Window → Animation → Animation**.
3.  Click **Create** and save the clip as `Player_Idle` in
    `Assets/Animations`.
4.  Enable the Record button and add these Scale keyframes:

  Time        Scale X   Scale Y   Scale Z
  --------- --------- --------- ---------
  0 sec           0.8       0.8         1
  0.5 sec         0.9       0.9         1
  1 sec           0.8       0.8         1

5.  Disable Record.
6.  Select the animation clip asset and enable **Loop Time** in its
    Inspector.

This creates a gentle pulsing effect while the Player is idle.

### 12.2 Player_Walk

1.  Select `Player` and create a new animation clip named `Player_Walk`
    in `Assets/Animations`.
2.  Enable Record and add Rotation Z keyframes:

  Time         Rotation Z
  ---------- ------------
  0 sec              -10°
  0.25 sec           +10°
  0.5 sec            -10°

3.  Disable Record.
4.  Enable **Loop Time** for the clip.

This creates a simple side-to-side tilting effect.

### 12.3 Player_Jump

1.  Select `Player` and create a new animation clip named `Player_Jump`
    in `Assets/Animations`.
2.  Enable Record and add Scale keyframes:

  Time         Scale X   Scale Y   Scale Z
  ---------- --------- --------- ---------
  0 sec            0.8       0.8         1
  0.15 sec         0.7       1.0         1
  0.3 sec          0.8       0.8         1

3.  Disable Record.
4.  Disable **Loop Time** for the clip.

This creates a short squash-and-stretch effect.

### Animation status

-   [x] `Player_Idle` clip created.
-   [x] `Player_Walk` clip created.
-   [x] `Player_Jump` clip created.
-   [ ] Create/configure Animator Controller states and parameters.
-   [ ] Add transitions so Idle, Walk and Jump switch automatically
    based on movement and ground detection.

The animation clips are created, but they are not yet connected to
gameplay logic. The Animator transition exercise is intentionally left
for a later step.

## 13. Create a reusable Coin Prefab

1. Select the `Coin` GameObject in the Hierarchy.
2. Give its Sprite Renderer a gold/orange colour so it is easy to identify.
3. Add a `CircleCollider2D` component.
4. Enable **Is Trigger** on the CircleCollider2D. This allows the Player to overlap the coin without being blocked by it.
5. Create `Assets/Prefabs`.
6. Drag the Coin from the Hierarchy into `Assets/Prefabs` to create a Prefab.
7. Drag multiple instances of the Coin Prefab into the scene and place them around the platforms.

## 14. Implement coin collection

### Set the Player tag

1. Select `Player` in the Hierarchy.
2. Set its Tag to `Player`. If the tag does not exist, choose **Add Tag**, create `Player`, then assign it to the Player GameObject.

### Create CoinCollection.cs

Create `Assets/Scripts/CoinCollection.cs`:

```csharp
using UnityEngine;

public class CoinCollection : MonoBehaviour
{
    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            Destroy(gameObject);
            Debug.Log("Coin Collected!");
        }
    }
}
```

Attach `CoinCollection` to the Coin Prefab (not just one scene instance), then apply the Prefab changes if prompted. Each coin instance will now use the same collection behaviour.

### Test coin collection

1. Press Play.
2. Move the Player into a coin.
3. Confirm that the coin disappears and `Coin Collected!` appears in the Console.

If the trigger does not fire, check that the Player is tagged `Player`, the Coin has a `CircleCollider2D` with **Is Trigger** enabled, and the Player has a Collider2D and Rigidbody2D.

## 15. Current completion checklist

-   [x] Unity 6.3 LTS Universal 2D project created.
-   [x] Scene saved as `01_2D_Basics`.
-   [x] Player, Coin, Obstacle, Ground, platforms and Background
    created.
-   [x] Environment arranged.
-   [x] Colliders added to Ground, platforms and Obstacle.
-   [x] Player Rigidbody2D and CircleCollider2D configured.
-   [x] Ground layer created and assigned.
-   [x] GroundCheck created and correctly positioned.
-   [x] Active Input Handling set to Both.
-   [x] PlayerMovement script created and attached.
-   [x] Horizontal movement, ground detection and jumping tested.
-   [x] Idle, Walk and Jump animation clips created.
-   [x] Coin Prefab created and multiple instances placed in the scene.
-   [x] Player tagged as `Player`.
-   [x] CoinCollection script attached to the Coin Prefab.
-   [x] Coin trigger collection tested successfully.
-   [ ] Add an on-screen score counter.

## 16. Next steps

1. Configure Animator Controller states, parameters and transitions.
2. Add a UI score counter and connect it to coin collection.
3. Test gameplay and organise project assets.
4. Build for Unity Web, test locally and deploy.

## Suggested repository structure

``` text
Unity-2D-Platformer/
├── Assets/
│   ├── Scripts/
│   │   ├── PlayerMovement.cs
│   │   └── CoinCollection.cs
│   ├── Scenes/
│   │   └── 01_2D_Basics.unity
│   ├── Animations/
│   │   ├── Player_Idle.anim
│   │   ├── Player_Walk.anim
│   │   └── Player_Jump.anim
│   └── Prefabs/
│       └── Coin.prefab
├── Packages/
├── ProjectSettings/
├── Documentation/
│   └── Unity_2D_Platformer_Guide.md
└── README.md
```

For a complete Unity project repository, include `Assets`, `Packages`
and `ProjectSettings`. Do not commit generated folders such as
`Library`, `Temp`, `Obj`, `Logs` or local build output. Only include
third-party assets if their licences permit redistribution.
