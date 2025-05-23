# UI #
## Main Menu ##

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UI;

public class MainMenu : MonoBehaviour
{

    public void Play()
    {
        SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex + 1);
        Time.timeScale = 1f;
    }

    public void Quit()
    {
        Application.Quit();
        Debug.Log("Player has quit the game");
    }

}

This chunk of code is for the main menu. This controls what happens when you press a button; for instance, when you press the play button, it will open the next active scene in the build index, which would be the main game. It would also unfreeze the game and make sure that you are able to actually load into the game without it freezing. The Quit variable is basically exiting out the application when the quit button is pressed. I had to attach the script to different events and had to make sure that the settings used were on the correct button.

## Pause Menu ##

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UI;

public class PauseMenu : MonoBehaviour
{

    public GameObject pauseMenu;
    public bool isPaused;

    // Start is called before the first frame update
    void Start()
    {
        pauseMenu.SetActive(false);
    }

    // Update is called once per frame
    void Update()
    {
        if (Input.GetKeyUp(KeyCode.P))
        {
            if (isPaused)
            {
                ResumeGame();
            }
            else
            {
                PauseGame();
            }
        }
    }
    void PauseGame()
    {
        pauseMenu.SetActive(true);
        Time.timeScale = 0f;
        isPaused = true;
        Cursor.lockState = CursorLockMode.None;
        Cursor.visible = true;
    }
    
    public void ResumeGame()
    {
        pauseMenu.SetActive(false);
        Time.timeScale = 1f;
        isPaused = false;
        Cursor.lockState = CursorLockMode.Locked;
        Cursor.visible = false;
    }


    public void MainMenuBtn()
    {
        SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex - 1);
        isPaused = false;
    }
}

This is the pause menu code. It is pretty simple and does not need a lot of explaining, but what it does is that it gets a gameObject called "pauseMenu" (you attach the pause menu to this in the inspector once you have completed the code) and then makes sure that it is false and is not active once the game starts. The next thing it does is look for an input, which is the "P" key, and it freezes the game once the key is pressed. It will then unlock your cursor as well and makes sure that you can see your cursor when navigating the pause menu. One of the buttons is called "Resume" and once it is pressed, it will unfreeze the game and lock your cursor back where it needs to be and hide it from the game, so that you can have that smooth transition into gameplay. If you press the main menu button, then it will load the main menu from the build index and set isPaused to false, so that you will be able to press play on the main menu screen and be able to actually play the game



## Options Menu ##

using JetBrains.Annotations;
using System.Collections;
using System.Collections.Generic;
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class OptionsMenu : MonoBehaviour
{
    [SerializeField] private TMP_Dropdown qualityDropdown;

    public TMP_Dropdown ResDropDown;
    public Toggle FullScreenToggle;

    Resolution[] AllResolutions;
    bool IsFullscreen;
    int SelectedResolution;
    List<Resolution> SelectedResolutionList = new List<Resolution>();   

    public void SetQualityLevelDropdown(int index)
    {
        QualitySettings.SetQualityLevel(index, false);
    }

    private void Start()
    {
        IsFullscreen = true;
        AllResolutions = Screen.resolutions;

        List<string> resolutionStringList = new List<string>();
        string newRes;
        foreach (Resolution res in AllResolutions)
        {
            newRes = res.width.ToString() + " x " + res.height.ToString();
            if (!resolutionStringList.Contains(newRes))
            {
                resolutionStringList.Add(newRes);
                SelectedResolutionList.Add(res);
            }
        }

        ResDropDown.AddOptions(resolutionStringList);
    }
    public void ChangeResolution()
    {
        SelectedResolution = ResDropDown.value;
        Screen.SetResolution(SelectedResolutionList[SelectedResolution].width, SelectedResolutionList[SelectedResolution].height, IsFullscreen);
    }

    public void ChangeFullScreen()
    {
        IsFullscreen = FullScreenToggle.isOn;
        Screen.SetResolution(SelectedResolutionList[SelectedResolution].width, SelectedResolutionList[SelectedResolution].height, IsFullscreen);
    }
}

There is a lot to unpack here, so I am going to try and make it as short as possible. This code basically makes sure that you are able to attach the right buttons, dropdowns and toggles to the right part in the inspector and makes it so that once you change a setting in the options menu using said buttons, it will change it according to what setting you have changed. For instance, if you want to change the fullscreen mode to off, IsFullscreen will be activated and the screen resolution will be set to the resolution of whatever the selected resolution is.

## Health Bar ##

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class HealthBar : MonoBehaviour
{
    [SerializeField]
    Image mainHealthBar, followHealthBar;

    [SerializeField]
    Color decreaseColour, increaseColour;

    [SerializeField]
    float maxHealth, currentHealth, followHealth, followSpeed = 2f;

    [SerializeField]
    float damage = 10;

    // Start is called before the first frame update
    private void Start()
    {
        currentHealth = maxHealth;
        followHealth = maxHealth;
    }

    // Update is called once per frame
    void Update()
    {
        mainHealthBar.fillAmount = currentHealth / maxHealth;
        followHealth = Mathf.Lerp(followHealth, currentHealth, Time.deltaTime * followSpeed);
        followHealthBar.color = currentHealth > followHealth ? increaseColour : decreaseColour;
        followHealthBar.transform.SetSiblingIndex(0);
        followHealthBar.fillAmount = followHealth / maxHealth;

        if (Input.GetKeyDown(KeyCode.H))
        {
            ReduceHealth();
        } 
        if (Input.GetKeyDown(KeyCode.Return))
        {
            IncreaseHealth();
        }

    }

    void ReduceHealth()
    {
        currentHealth = Mathf.Clamp(currentHealth - damage, 0, maxHealth);   
    }
    void IncreaseHealth()
    {
        currentHealth = Mathf.Clamp(currentHealth + damage, 0, maxHealth);   
    }
    
    
}

This is a simple health bar and what happens is that when you press the H key, the main image for the health will go down with another image following in suit, showing the player that they are currently taking damage and also how much health is being taken away from them. I tried to make it so that the health will regenerate and have a blue line instead showing that the player is healing, but that proved difficult so I left it to how it was and kept the regeneration part of the code.

## HUD Manager ##

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class HUDManager : MonoBehaviour
{
    [SerializeField]
    private Canvas mainMenu;
    
    private void Start()
    {
        AddUIToScreen(mainMenu);
    }
    public static Canvas AddUIToScreen(Canvas Menu)
    {
        if (Menu != null)
        { 
           return Instantiate(Menu);
        }
        else
        {
            Debug.LogError("No valid UI prefab to spawn");
        }
        return null;
    }

    public static void RemoveUIFromScreen(Canvas ui)
    {
        if (ui != null)
        {
            Destroy(ui.gameObject);
        }
        else
        {
            Debug.LogWarning("Destroying invalid UI");
        }
    }
}

This HUD manager does what the name says. It manages the HUD. Specifically the canvas' for the main menu and making sure that when the game starts, the main menu will appear and then disappear when it needs to.


# Player #
## Movement ##

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using TMPro;

public class PlayerMovement : MonoBehaviour
{
    [Header("Movement")]
    public float moveSpeed;
    public float sprintSpeed;
    public float walkSpeed;

    public float dashSpeed;
    public float dashSpeedChangeFactor;

    public float maxYSpeed;

    public float groundDrag;

    [Header("Jumping")]
    public float jumpForce;
    public float jumpCooldown;
    public float airMultiplier;
    bool readyToJump;

    [Header("Crouching")]
    public float crouchSpeed;
    public float crouchYScale;
    private float startYScale;

    [Header("Keybinds")]
    public KeyCode jumpKey = KeyCode.Space;
    public KeyCode sprintKey = KeyCode.LeftShift;
    public KeyCode crouchKey = KeyCode.LeftControl;

    [Header("Ground Check")]
    public float playerHeight;
    public LayerMask whatIsGround;
    bool grounded;

    [Header("Slope Handling")]
    public float maxSlopeAngle;
    private RaycastHit slopeHit;
    private bool exitingSlope;


    public Transform orientation;

    float horizontalInput;
    float verticalInput;

    Vector3 moveDirection;

    Rigidbody rb;

    public MovementState state;
    public enum MovementState
    {
        walking,
        sprinting,
        crouching,
        dashing,
        air
    }

    public bool dashing;

    private void Start()
    {
        rb = GetComponent<Rigidbody>();
        rb.freezeRotation = true;

        readyToJump = true;

        startYScale = transform.localScale.y;
    }

    private void Update()
    {
        //Ground Check
        grounded = Physics.Raycast(transform.position, Vector3.down, playerHeight * 0.5f + 0.2f, whatIsGround);

        MyInput();
        SpeedControl();
        StateHandler();

        //Handle Drag
        if (state == MovementState.walking || state == MovementState.sprinting || state == MovementState.crouching)
        {
            rb.drag = groundDrag;
        }
        else
        {
            rb.drag = 0;
        }
    }

    private void FixedUpdate()
    {
        MovePlayer();   
    }

    private void MyInput()
    {
        horizontalInput = Input.GetAxisRaw("Horizontal");
        verticalInput = Input.GetAxisRaw("Vertical");

        //When to jump
        if(Input.GetKey(jumpKey) && readyToJump && grounded)
        {
            readyToJump = false;

            Jump();

            Invoke(nameof(ResetJump), jumpCooldown);
        }

        //Start Crouch
        if(Input.GetKeyDown(crouchKey))
        {
            transform.localScale = new Vector3(transform.localScale.x, crouchYScale, transform.localScale.z);
            rb.AddForce(Vector3.down * 5f, ForceMode.Impulse);
        }

        //Stop Crouch
        if (Input.GetKeyUp(crouchKey))
        {
            transform.localScale = new Vector3(transform.localScale.x, startYScale, transform.localScale.z);
        }
    }

    private float desiredMoveSpeed;
    private float lastDesiredMoveSpeed;
    private MovementState lastState;
    private bool keepMomentum;

    private void StateHandler()
    {
        // Mode - Dashing
        if (dashing)
        {
            state = MovementState.dashing;
            desiredMoveSpeed = dashSpeed;
            speedChangeFactor = dashSpeedChangeFactor;
        }

        //Mode - Crouching
        else if (Input.GetKey(crouchKey))
        {
            state = MovementState.crouching;
            desiredMoveSpeed = crouchSpeed;
        }
        
        //Mode - Sprinting
        else if(grounded && Input.GetKey(sprintKey))
        {
            state = MovementState.sprinting;
            desiredMoveSpeed = sprintSpeed;    
        }

        //Mode - Walking
        else if(grounded)
        {
            state = MovementState.walking;
            desiredMoveSpeed = walkSpeed;
        }

        //Mode - Air
        else
        {
            state = MovementState.air;

            if (desiredMoveSpeed < sprintSpeed)
            {
                desiredMoveSpeed = walkSpeed;
            }
            else
            {
                desiredMoveSpeed = sprintSpeed;
            }

            bool desireMoveSpeedHasChanged = desiredMoveSpeed != lastDesiredMoveSpeed;
            if (lastState == MovementState.dashing) keepMomentum = true;

            if (desireMoveSpeedHasChanged)
            {
                if (keepMomentum)
                {
                    StopAllCoroutines();
                    StartCoroutine(SmoothlyLerpMoveSpeed());
                }
                else
                {
                    moveSpeed = desiredMoveSpeed;
                }
            }

            lastDesiredMoveSpeed = desiredMoveSpeed;
            lastState = state;
        }
    }

    private float speedChangeFactor;
    private IEnumerator SmoothlyLerpMoveSpeed()
    {
        // smoothly lerp movementSpeed to desired value

        float time = 0;
        float difference = Mathf.Abs(desiredMoveSpeed - moveSpeed);
        float startValue = moveSpeed;

        float boostFactor = speedChangeFactor;

        while (time < difference)
        {
            moveSpeed = Mathf.Lerp(startValue, desiredMoveSpeed, time / difference);

            time += Time.deltaTime + boostFactor;

            yield return null;
        }

        moveSpeed = desiredMoveSpeed;
        speedChangeFactor = 1f;
        keepMomentum = false;
    }

    private void MovePlayer()
    {
        if (state == MovementState.dashing) return;
        // Calculate movement direction
        moveDirection = orientation.forward * verticalInput + orientation.right * horizontalInput;

        //On Slope
        if (OnSlope() && !exitingSlope)
        {
            rb.AddForce(GetSlopeMoveDirection() * moveSpeed * 20f, ForceMode.Force);

            if (rb.velocity.y > 0)
            {
                rb.AddForce(Vector3.down * 80f, ForceMode.Force);
            }
        }

        //On Ground
        if (grounded)
        {
            rb.AddForce(moveDirection.normalized * moveSpeed * 10f, ForceMode.Force);
        }
        
        //In Air
        else if (!grounded)
        {
            rb.AddForce(moveDirection.normalized * moveSpeed * 10f * airMultiplier, ForceMode.Force);
        }

        //turn gravity off while on slope
        rb.useGravity = !OnSlope();
        

    }

    private void SpeedControl()
    {
        //Limiting speed on slope
        if(OnSlope() && !exitingSlope)
        {
            if (rb.velocity.magnitude > moveSpeed)
            {
                rb.velocity = rb.velocity.normalized * moveSpeed;
            }
        }

        //Limiting speed on ground or in air
        else
        {
            Vector3 flatVel = new Vector3(rb.velocity.x, 0f, rb.velocity.z);

            //Limit Velocity
            if (flatVel.magnitude > moveSpeed)
            {
                Vector3 limitedVel = flatVel.normalized * moveSpeed;
                rb.velocity = new Vector3(limitedVel.x, rb.velocity.y, limitedVel.z);
            }
        }

        //limit y vel
        if(maxYSpeed != 0 && rb.velocity.y > maxYSpeed)
        {
            rb.velocity = new Vector3(rb.velocity.x, maxYSpeed);
        }

    }

    private void Jump()
    {
        exitingSlope = true;    

        //Reset Y velocity
        rb.velocity = new Vector3(rb.velocity.x, 0f, rb.velocity.z);

        rb.AddForce(transform.up * jumpForce, ForceMode.Impulse);
    }

    private void ResetJump()
    {
        readyToJump = true;

        exitingSlope = false;
    }

    private bool OnSlope()
    {
        if(Physics.Raycast(transform.position, Vector3.down, out slopeHit, playerHeight * 0.5f + 0.3f))
        {
            float angle = Vector3.Angle(Vector3.up, slopeHit.normal);
            return angle < maxSlopeAngle && angle != 0;
        }
        
        return false;
    }

    private Vector3 GetSlopeMoveDirection()
    {
        return Vector3.ProjectOnPlane(moveDirection, slopeHit.normal).normalized;
    }
}

I am not going to fully explain this code, but I will explain the key parts that you need to know. The main parts that you need to know are the key pressing, so when a key is pressed, the player will move a certain direction depending on which key is pressed, they will crouch or they will sprint if they are moving. If they are not moving, then obviously they will not be sprinting and will instead be standing still not doing anything. They are also able to jump which was difficult to get done at first and I ran into some complications, but I was able to get it working somewhat properly. However, the player still has a floaty feel to them and does not have enough weight to be realistic. There is also stuff on here for slope movement, so when you are on a slope, you will slide down it and be able to keep momentum, but this also proved difficult because you are able to run up it fully without sliding back down at a certain point. This is because the gravity gets shut off which makes the player weightless and in doing so, allows them to float up the slope.

## Dashing ##

using System.Collections;
using System.Collections.Generic;
using System.Runtime.CompilerServices;
using UnityEngine;

public class Dashing : MonoBehaviour
{
    [Header("References")]
    public Transform orientation;
    public Transform playerCam;
    private Rigidbody rb;
    private PlayerMovement pm;

    [Header("Dashing")]
    public float dashForce;
    public float dashUpwardForce;
    public float maxDashYSpeed;
    public float dashDuration;

    [Header("CameraEffects")]
    public PlayerCam cam;
    public float dashFov;

    [Header("Settings")]
    public bool useCameraForward = true;
    public bool allowAllDirections = true;
    public bool disableGravity = false;
    public bool resetVel = true;

    [Header("Cooldown")]
    public float dashCd;
    private float dashCdTimer;

    [Header("Input")]
    public KeyCode dashKey = KeyCode.E;

    private void Start()
    {
        rb = GetComponent<Rigidbody>();
        pm = GetComponent<PlayerMovement>();
    }

    private void Update()
    {
        if (Input.GetKeyDown(dashKey))
        {
            Dash();
        }

        if (dashCdTimer > 0)
        {
            dashCdTimer -= Time.deltaTime;  
        }
    }

    private void Dash()
    {
        if (dashCdTimer > 0)
        {
            return;
        }
        else
        {
            dashCdTimer = maxDashYSpeed;
        }

        pm.dashing = true;
        pm.maxYSpeed = maxDashYSpeed;

        cam.DoFov(dashFov);

        Transform forwardT;

        if (useCameraForward)
        {
            forwardT = playerCam; /// where you're looking
        }
        else
        {
            forwardT = orientation; /// where you're facing (no up or down)
        }

        Vector3 direction = GetDirection(forwardT);

        Vector3 forceToApply = direction * dashForce + orientation.up * dashUpwardForce;

        if (disableGravity)
        {
            rb.useGravity = false;
        }

        delayedForceToApply = forceToApply;
        Invoke(nameof(DelayedDashForce), 0.025f);

        Invoke(nameof(ResetDash), dashDuration);
    }

    private Vector3 delayedForceToApply;
    private void DelayedDashForce()
    {
        if (resetVel)
        {
            rb.velocity = Vector3.zero;

            rb.AddForce(delayedForceToApply, ForceMode.Impulse);
        }

    }

    private void ResetDash()
    {
        pm.dashing = false;
        pm.maxYSpeed = 0;

        cam.DoFov(85f);

        if (disableGravity)
        {
            rb.useGravity = true;
        }
    }

    private Vector3 GetDirection(Transform forwardT)
    {
        float horizontalInput = Input.GetAxisRaw("Horizontal");
        float verticalInput = Input.GetAxisRaw("Vertical");

        Vector3 direction = new Vector3();

        if (allowAllDirections)
        {
            direction = forwardT.forward * verticalInput + forwardT.right * horizontalInput;
        }
        else
        {
            direction = forwardT.forward;
        }

        if (verticalInput == 0 && horizontalInput == 0)
        {
            direction = forwardT.forward;
        }

        return direction.normalized;
    }
}


This is the code for dashing. This basically gets the direction of the player and increases their speed by double in a quick succession so that they are able to dash in any direction that they want to. I had a massive problem with this because it would not actually make the player dash and still does not work to this day, but I tried everything and still no luck with it. 

## Camera ##

### Player Camera ###

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PlayerCam : MonoBehaviour
{
    public float sensX;
    public float sensY;
    
    public Transform orientation;

    float xRotation;
    float yRotation;

    private void Start()
    {
        Cursor.lockState = CursorLockMode.Locked;
        Cursor.visible = false;
    }

    private void Update()
    {
        //Get mouse input
        float mouseX = Input.GetAxisRaw("Mouse X") * Time.deltaTime * sensX;
        float mouseY = Input.GetAxisRaw("Mouse Y") * Time.deltaTime * sensY;

        yRotation += mouseX;

        xRotation -= mouseY;
        xRotation = Mathf.Clamp(xRotation, -90f, 90f);

        // Rotate Camera and orientation
        transform.rotation = Quaternion.Euler(xRotation, yRotation, 0);
        orientation.rotation = Quaternion.Euler(0, yRotation, 0);
    }

    public void DoFov(float endValue)
    {
        GetComponent<Camera>().fieldOfView = endValue;
    }
}

This camera code gets the players inputs and makes it so that when they move the mouse, the player can look around the map and be able to see to a certain degree. I made it so that the player is not able to see past 90 degrees up and down because that would have made the camera a 360 degree camera and allowed the player to look everywhere including diagonally.


### Move Camera ###

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class MoveCamera : MonoBehaviour
{
    public Transform cameraPosition;

    private void Update()
    {
        transform.position = cameraPosition.position;
    }
}

This moves the camera with the player

## Projectile ##

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class ProjectileAddon : MonoBehaviour
{
    private Rigidbody rb;

    private bool targetHit;

    private void Start()
    {
        rb = GetComponent<Rigidbody>();
    }

    private void OnCollisionEnter(Collision collision)
    {
        //make sure only to stick to the first target you hit
        if (targetHit)
        {
            return;
        }
        else
        {
            targetHit = true;
        }

        //make sure projectile sticks to surface
        rb.isKinematic = true;

        //make sure projectile moves with the target
        transform.SetParent(collision.transform);
    }
}

This is getting the rigidbody from the projectile I made for attacking and is making it so that when the ball touches a surface, it will stick to them like throwing a throwing knife at an enemy.


## Throwing ##

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using TMPro;

public class ThrowingTutorial : MonoBehaviour
{
    [Header("References")]
    public Transform cam;
    public Transform attackPoint;
    public GameObject objectToThrow;

    [Header("Settings")]
    public int totalThrows;
    public float throwCooldown;

    [Header("Throwing")]
    public KeyCode throwKey = KeyCode.Mouse0;
    public float throwForce;
    public float throwUpwardForce;

    bool readyToThrow;

    private void Start()
    {
        readyToThrow = true;
    }

    private void Update()
    {
        if (Input.GetKeyDown(throwKey) && readyToThrow && totalThrows > 0)
        {
            Throw();
        }
    }

    private void Throw()
    {
        readyToThrow = false;

        // instantiate object to throw
        GameObject projectile = Instantiate(objectToThrow, attackPoint.position, cam.rotation);

        // get rigidbody component
        Rigidbody projectileRb = projectile.GetComponent<Rigidbody>();

        // calculate direction
        Vector3 forceDirection = cam.transform.forward;

        RaycastHit hit;

        if (Physics.Raycast(cam.position, cam.forward, out hit, 500f))
        {
            forceDirection = (hit.point - attackPoint.position).normalized;
        }

        // add force
        Vector3 forceToAdd = forceDirection * throwForce + transform.up * throwUpwardForce;

        projectileRb.AddForce(forceToAdd, ForceMode.Impulse);

        totalThrows--;

        // implement throwCooldown
        Invoke(nameof(ResetThrow), throwCooldown);
    }

    private void ResetThrow()
    {
        readyToThrow = true;
    }
}

This allows the player to "throw" the projectile at enemies and adds force and upwards force just in case if I wanted to make grenades or wanted to add heavy objects you can throw. It also checks to make sure that you are ready to throw after the cooldown happens and once you have shot a certain amount of projectiles, it will stop you from being able to throw anymore.

# Enemy #
## State ##

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public abstract class State : MonoBehaviour
{
    protected StateManager owningManager;
    private void Start()
    {
        if(this.gameObject.GetComponentInParent<StateManager>() != null)
        {
            owningManager = this.gameObject.GetComponentInParent<StateManager>();
        }
    }

    public abstract void StateUpdated();

    public abstract void StateStarted();
}

This creates an owning manager and allows for the abstract void variables to be used in other lines of code without the need to constantly type out the same line of code over and over again.

## State Manager ##

using System.Collections;
using System.Collections.Generic;
using Unity.Burst.CompilerServices;
using UnityEngine;
using UnityEngine.AI;

[RequireComponent(typeof(NavMeshAgent))]

public class StateManager : MonoBehaviour
{
    [HideInInspector]
    public NavMeshAgent agent => this.GetComponent<NavMeshAgent>();

    [SerializeField]
    LayerMask layerMask;

    [SerializeField]
    State patrolState;

    [SerializeField]
    State chaseState;

    [SerializeField]
    Transform playerPos;

    public float distance = 10f;

    [SerializeField]
    State currentState;

    private void Start()
    {
        
        if (currentState != null)
        {
            currentState.StateStarted();
        }
    }
    // Update is called once per frame
    void Update()
    {
        RunCurrentState();

        if (Vector3.Distance(this.gameObject.transform.position, playerPos.position) <= distance)
        {
            Vector3 forward = transform.TransformDirection(Vector3.forward);
            Vector3 toOther = Vector3.Normalize(playerPos.position - transform.position);

            if (Vector3.Dot(forward, toOther) > 0)
            {
                
                ChangeState(chaseState);
            }
            else
            {
                ChangeState(patrolState);
            }

            RaycastHit hit;
            if (Physics.Raycast(transform.position, (playerPos.position - transform.position).normalized, out hit, distance, layerMask))
            {
                if (hit.transform != playerPos)
                {
                    Debug.Log("Player is out of sight");

                    ChangeState(patrolState);
                }
                else
                {
                    Debug.Log("Player is in sight");

                    ChangeState(chaseState);
                }
            }
        }
       
    }
    private void RunCurrentState()
    {

        if(currentState != null)
        {
            currentState.StateUpdated();
        }
    }

   public void ChangeState(State newState)
   {
        if(newState != null && newState != currentState)
        {
            currentState = newState;
            currentState.StateStarted();
        }
   }
    
}

This manages all the states and makes sure that they change state smoothly. It also makes sure that the enemy AI can start a new state as well as run the state that it is currently in. I also added a raycast so that when the player is out of sight, the enemy will stop chasing and instead patrol back to its set waypoints

## Chase State ##

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class ChaseState : State
{
    [SerializeField]
    Transform playerPos;
    public override void StateStarted()
    {
        
    }

    public override void StateUpdated()
    {
        if(playerPos != null)
        {
            owningManager.agent.destination = playerPos.position;
        }
    }
}

The chase state was really easy to do and took me and rhys little to no time to do. This allows the enemy AI to get the players position when they are in range and follow them until they get out of the set range.


## Patrol State ##

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PatrolState : State
{

    [SerializeField]
    private PatrolManager currentPatrol;

    private WaypointData currentWaypoint;

    [SerializeField]
    private float minDistance = 0.5f;

    [SerializeField]
    private float waitTime = 1.5f;

    private bool delayed;

    public override void StateStarted()
    {
        if (currentPatrol != null)
        {
            currentWaypoint = currentPatrol.GetFirstWaypoint();
            owningManager.agent.destination = currentWaypoint.pos;
        }
    }
    public override void StateUpdated()
    {
        if(currentPatrol != null)
        {
            if (Vector3.Distance(this.transform.position, currentWaypoint.pos) < minDistance && !delayed)
            {
                delayed = true;
                StartCoroutine(StopAtPatrolPoint());
            }
        }
    }

    IEnumerator StopAtPatrolPoint()
    {
        yield return new WaitForSeconds(waitTime);
        currentWaypoint = currentPatrol.GetNextPoint(currentWaypoint.index);
        owningManager.agent.destination = currentWaypoint.pos;
        delayed = false;
    }
}

I created some waypoints and made it so that the enemy will move between these waypoints constantly; stopping at each one for a second and moving onto the next until they get interupted by the player. 


