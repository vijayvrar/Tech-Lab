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
3.  In the `Assets` folder, create a folder named `Scenes`.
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

Use the Transform component to set positions and scales. Use Sprite
Renderer to set colours.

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

Suggested colours: - Player: blue - Coin: gold/orange - Obstacle: red -
Ground and platforms: a contrasting dark colour - Background: a
contrasting colour

## 5. Add platform and obstacle colliders

Add a `BoxCollider2D` component to: - `Ground` - `Platform_01` -
`Platform_02` - `Platform_03` - `Obstacle`

## 6. Configure Player physics

Select `Player` and add: - `Rigidbody2D` - `CircleCollider2D`

Configure `Rigidbody2D`: - Body Type: `Dynamic` - Gravity Scale: `1` -
Constraints → Freeze Rotation Z: enabled

Enter Play mode and verify that the Player falls under gravity and lands
on the Ground or a platform.

## 7. Create and assign the Ground layer

1.  Open the **Layer** dropdown in the Inspector and choose **Add
    Layer**.
2.  Create a layer named `Ground`.
3.  Assign the `Ground` layer to `Ground`, `Platform_01`, `Platform_02`
    and `Platform_03`.
4.  Assign `Obstacle` to `Ground` too if the Player should be able to
    stand and jump on it.

## 8. Create GroundCheck

1.  In the Hierarchy, right-click `Player`.
2.  Choose **Create Empty**.
3.  Rename the child object `GroundCheck`.
4.  Set its **local position** to:
    -   X = `0`
    -   Y = `-0.5`
    -   Z = `0`

**Troubleshooting note:** If ground detection remains `False`, check
that GroundCheck is positioned just below the Player. In one test, it
was accidentally set to local X = `6`, Y = `-2.66`. Changing it to
`(0, -0.5, 0)` fixed ground detection and jumping.

## 9. Configure Active Input Handling

The movement script in this exercise uses the legacy Input Manager API
(`Input.GetAxis` and `Input.GetKeyDown`).

If Unity reports an input handling exception: 1. Stop Play mode. 2. Open
**Edit → Project Settings → Player**. 3. Find **Other Settings →
Configuration**. 4. Set **Active Input Handling** to `Both`. 5. Restart
the Unity Editor if prompted.

## 10. Create the PlayerMovement script

1.  In `Assets`, create a folder named `Scripts`.
2.  Create a C# script named `PlayerMovement.cs`.
3.  Replace its contents with:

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

Unity 6 supports `Rigidbody2D.linearVelocity`, used here for the jump
velocity.

## 11. Attach and configure PlayerMovement

1.  Select `Player`.
2.  Attach `PlayerMovement.cs` to it.
3.  Set the script fields in the Inspector:

  -----------------------------------------------------------------------
  Field                               Value
  ----------------------------------- -----------------------------------
  Move Speed                          5

  Jump Force                          8

  Ground Check                        Drag the `GroundCheck` child
                                      Transform into this field

  Ground Layer                        Select `Ground`
  -----------------------------------------------------------------------

## 12. Test movement and jumping

Enter Play mode and test: - `A` / `D` or Left / Right Arrow: move left
and right. - `Space`: jump when GroundCheck detects a collider on the
Ground layer.

### Troubleshooting: jump does not work

If the Player moves but cannot jump, check: 1. The `GroundCheck`
reference is assigned in the `PlayerMovement` component. 2. The
`Ground Layer` field is set to `Ground`, not `Nothing`. 3. Ground and
platforms are assigned to the `Ground` layer. 4. GroundCheck has local
position `(0, -0.5, 0)`.

For temporary diagnosis, add this line immediately after the
`Physics2D.OverlapCircle` check:

``` csharp
Debug.Log("Grounded: " + isGrounded);
```

When the Player is standing on a surface assigned to the Ground layer,
the Console should report `Grounded: True`. Remove the diagnostic log
after testing.

## 13. Current completion checklist

-   [x] Unity 6.3 LTS Universal 2D project created.
-   [x] Scene saved as `01_2D_Basics`.
-   [x] Player, Coin, Obstacle, Ground, platforms and Background
    created.
-   [x] Environment arranged and colours assigned.
-   [x] Background sorting order set to `-10`.
-   [x] BoxCollider2D added to Ground, platforms and Obstacle.
-   [x] Player Rigidbody2D and CircleCollider2D configured.
-   [x] Ground layer created and assigned.
-   [x] GroundCheck child created and correctly positioned.
-   [x] Active Input Handling set to Both.
-   [x] PlayerMovement script created and attached.
-   [x] Horizontal movement tested.
-   [x] Ground detection and jumping tested successfully.

## 14. Next steps

The following activities are planned but not yet completed: 1. Create
Idle, Walk and Jump animation clips. 2. Configure Animator parameters
and transitions so animations switch automatically. 3. Create a reusable
Coin Prefab. 4. Configure the Player tag and implement coin collection.
5. Add an on-screen score counter (optional extension). 6. Build for
Unity Web, test locally and deploy.

## Suggested repository structure

``` text
Unity-2D-Platformer/
├── Assets/
│   ├── Scripts/
│   │   └── PlayerMovement.cs
│   ├── Scenes/
│   │   └── 01_2D_Basics.unity
│   ├── Animations/
│   └── Prefabs/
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
