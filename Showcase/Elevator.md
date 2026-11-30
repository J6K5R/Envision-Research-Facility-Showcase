
# Elevator – Timeline Animation

This example demonstrates the use of Unreal Engine's Timeline system to control elevator movement and door animations.

## Timeline Initialization

Brief description of how Timeline callbacks are bound and configured.

```cpp
FOnTimelineFloat ProgressUpdate;
ProgressUpdate.BindUFunction(this, FName("ElevatorUpdate"));

FOnTimelineEvent FinishedEvent;
FinishedEvent.BindUFunction(this, FName("ElevatorFinished"));

FOnTimelineFloat DoorProgressUpdate;
DoorProgressUpdate.BindUFunction(this, FName("ElevatorDoorUpdate"));

FOnTimelineEvent DoorFinishedEvent;
DoorFinishedEvent.BindUFunction(this, FName("ElevatorDoorFinished"));

if (CurveTimeline)
{
    ElevatorTimeline.AddInterpFloat(CurveTimeline, ProgressUpdate);
}

if (CurveDoorTimeline)
{
    ElevatorDoorTimeline.AddInterpFloat(CurveDoorTimeline, DoorProgressUpdate);
}

ElevatorTimeline.SetTimelineFinishedFunc(FinishedEvent);
ElevatorDoorTimeline.SetTimelineFinishedFunc(DoorFinishedEvent);
```

## Movement and Animation

Brief description of how interpolation is used to update the elevator and door positions.

```cpp
void AElevator::ElevatorUpdate(float Alpha)
{
    FVector NewLocation = FMath::Lerp(
        ElevatorStartLocation,
        ElevatorEndLocation,
        Alpha
    );

    SetActorLocation(NewLocation);
}

void AElevator::ElevatorDoorUpdate(float Alpha)
{
    FVector NewLDoorLocation = FMath::Lerp(
        ElevatorLDoorLocation,
        ElevatorLEndDoorLocation,
        Alpha
    );

    FVector NewRDoorLocation = FMath::Lerp(
        ElevatorLDoorLocation,
        ElevatorREndDoorLocation,
        Alpha
    );

    ElevatorLDoorMesh->SetRelativeLocation(NewLDoorLocation);
    ElevatorRDoorMesh->SetRelativeLocation(NewRDoorLocation);
}

void AElevator::ElevatorFinished()
{
    if (elevatorState == State::eFloor0)
    {
        elevatorState = State::eFloor1;
        bElevUnlocked = false;
        ElevatorDoorTimeline.Play();
    }
    else
    {
        elevatorState = State::eFloor0;
        bElevUnlocked = true;
        ElevatorDoorTimeline.Play();
    }
}
```
