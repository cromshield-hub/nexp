# Architecture UML

This diagram represents the hierarchical structure and the snapshot mechanism for the Multi-NVMe Manager.

```mermaid
classDiagram
    class DeviceManager {
        -vector~PhysicalDrivePtr~ drives_
        -map~int, NvmeFunctionPtr~ id_map_
        +Initialize(Config config)
        +GetFunctionById(int id) NvmeFunctionPtr
    }

    class PhysicalDrive {
        -string pci_bus_addr_
        -vector~NvmeFunctionPtr~ functions_
        +AddFunction(NvmeFunctionPtr func)
    }

    class NvmeFunction {
        -int id_
        -string bdf_
        -DeviceType type_
        -shared_ptr~const DeviceMetadata~ current_snapshot_
        -mutex metadata_mutex_
        +GetSnapshot() shared_ptr~const DeviceMetadata~
        +UpdateMetadata(DeviceMetadata new_data)
        +SubmitAdminCmd(Cmd cmd)
        +SubmitIoCmd(Cmd cmd)
    }

    class DeviceMetadata {
        +uint64_t version
        +time_t timestamp
        +IdentifyController id_ctrl
        +IdentifyNamespace id_ns
        +PciConfig pci_info
    }

    class NvmeAccessor {
        -DeviceManager& manager_
        +GetTarget(int id) NvmeFunctionPtr
        +GetTarget(string bdf) NvmeFunctionPtr
    }

    DeviceManager "1" *-- "many" PhysicalDrive : owns
    PhysicalDrive "1" *-- "many" NvmeFunction : manages (PF/VF)
    NvmeFunction "1" o-- "1" DeviceMetadata : snapshots
    NvmeAccessor ..> DeviceManager : uses to find targets
```

## Key Concepts

1.  **Ownership**: `DeviceManager` is the root container. It holds `PhysicalDrive` objects, which in turn group `NvmeFunction` objects (representing PFs or VFs).
2.  **Snapshotting**: `NvmeFunction` holds a `shared_ptr` to an immutable `DeviceMetadata`. When an update occurs, a new object is created and the pointer is swapped.
3.  **Access**: `NvmeAccessor` provides a simplified interface for Test Cases to retrieve specific functions without navigating the full topology.
