# ApexRacer 3D — Unity Multiplayer Racing Game

![Multiplayer Racing](docs/banner.png)

An open-source **3D Unity car racing game** featuring custom car and track models, follow-camera physics, and online multiplayer lobby support powered by **SWNetwork**.

---

## What's inside

| Component | Location |
| :--- | :--- |
| **Car & camera physics** | `Finnished/Assets/Scripts/CarMovement.cs`, `CameraFollow.cs` |
| **Game flow & HUD** | `Finnished/Assets/Scripts/GameSceneManager.cs`, `GUIManager.cs` |
| **Multiplayer lobbies** | `Finnished/Assets/SWNetwork/Scripts/Lobby.cs` |
| **3D models & prefabs** | `Finnished/Assets/Models/` (`car.fbx`, `track.fbx`), `Finnished/Assets/Prefabs/` (`Player.prefab`, `SpawnPoint.prefab`) |
| **Materials** | `Finnished/Assets/Materials/` (`FinishLine`, `track`, `wall`, `ground`) |

---

## Getting started

1. Install **Unity Hub** and a compatible Unity Editor version.
2. Clone the repository:
   ```sh
   git clone https://github.com/Alivavi0054/ApexRacer-3D.git
   ```
3. In Unity Hub, click **Add** and select the `Finnished/` folder.
4. Open the main scene and press **Play** in the Unity Editor.

Found a bug or want to experiment with the code? Feel free to open an issue or fork the repo.

---

## License

This project is licensed under the [MIT License](LICENSE).
