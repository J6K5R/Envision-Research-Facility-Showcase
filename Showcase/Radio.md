
# Radio – Interaction State Management

This implementation demonstrates a state-driven interaction system for an in-game radio object.

The radio manages different interaction stages, handles audio playback and communicates with other gameplay systems through the Game Instance Subsystem.

## Event Handling

The radio subscribes to events dispatched by the Game Instance Subsystem. When a matching event is received, the internal state is updated to reflect the current progression of the game.

```cpp
void ARadio::FinalRoomTrigger(EInteractionEvent EventType)
{
    if (ListenEventType != EventType) return;

    StoryEvent = FinalRoomReached;
}
```

Event subscription during initialization:

```cpp
auto GameInstance = GetGameInstance();

UIS_GameInstanceSubsystem* Subsystem =
    GameInstance->GetSubsystem<UIS_GameInstanceSubsystem>();

Subsystem->EventDispatcher.AddDynamic(
    this,
    &ARadio::FinalRoomTrigger
);
```

## Interaction Logic

The interaction logic depends on the current state of the radio. Each state determines how the object responds to player interaction.

```cpp
void ARadio::Interact_Implementation(AActor* Interactor)
{
    if (!AudioComponent) return;

    PlayerInteractor = Interactor;

    if (StoryEvent == Active)
    {
        PlayerInteractor->DisableInput(PlayerController);

        AudioComponent->Play();

        if (IsValid(IntroSubtitlesWidget))
            IntroSubtitlesWidget->AddToViewport();

        StoryEvent = IntroComplited;
    }
    else if (StoryEvent == IntroComplited)
    {
        if (!ShortStaticSound) return;

        AudioComponent->SetSound(ShortStaticSound);
        AudioComponent->Play();

        PlayerInteractor->DisableInput(PlayerController);

        UE_LOG(LogTemp, Warning, TEXT("Transmition completed, do something"));
    }
    else if (StoryEvent == FinalRoomReached)
    {
        UE_LOG(LogTemp, Warning, TEXT("Go to UFO"));
    }
}
```

## Audio and Player Input Management

Audio playback is integrated with player input management. Player controls are temporarily disabled during radio transmissions and restored when audio playback finishes.

```cpp
void ARadio::EnablePlayerInput()
{
    PlayerInteractor->EnableInput(PlayerController);
}
```

Audio completion callback registration:

```cpp
AudioComponent->OnAudioFinishedNative.AddUFunction(
    this,
    "EnablePlayerInput"
);
```
