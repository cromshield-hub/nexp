# Design Pseudo-Code

This document provides a C++ pseudo-code implementation of the Multi-NVMe Manager.

## 1. Metadata and Snapshots

```cpp
// device_metadata.hpp
struct DeviceMetadata {
    uint64_t version_ = 0;
    std::chrono::system_clock::time_point timestamp_;
    
    // NVMe specific data
    IdentifyController id_ctrl_;
    IdentifyNamespace id_ns_;
    PciConfig pci_info_;

    bool IsOutdated(const DeviceMetadata& other) const {
        return version_ < other.version_;
    }
};

// nvme_function.hpp
class NvmeFunction {
public:
    // Returns a thread-safe snapshot
    std::shared_ptr<const DeviceMetadata> GetSnapshot() {
        std::lock_guard<std::mutex> lock(metadata_mutex_);
        return current_snapshot_;
    }

    // Explicitly updated by an external manager or monitoring thread
    void UpdateMetadata(const DeviceMetadata& new_data) {
        auto updated_data = std::make_shared<DeviceMetadata>(new_data);
        updated_data->version_++;
        updated_data->timestamp_ = std::chrono::system_clock::now();

        std::lock_guard<std::mutex> lock(metadata_mutex_);
        current_snapshot_ = std::move(updated_data);
    }

private:
    std::mutex metadata_mutex_;
    std::shared_ptr<const DeviceMetadata> current_snapshot_;
};
```

## 2. Topology Management

```cpp
// physical_drive.hpp
class PhysicalDrive {
public:
    void AddFunction(std::shared_ptr<NvmeFunction> func) {
        functions_.push_back(func);
    }

private:
    std::string pci_bus_addr_;
    std::vector<std::shared_ptr<NvmeFunction>> functions_; // Supports SRIOV (PF/VFs)
};

// device_manager.hpp
class DeviceManager {
public:
    void Initialize(const Config& config) {
        for (const auto& item : config.items) {
            auto func = std::make_shared<NvmeFunction>(item.id, item.bus, item.type);
            
            // Find or create PhysicalDrive based on Bus address
            auto drive = GetOrCreatePhysicalDrive(item.bus);
            drive->AddFunction(func);
            
            // Map for easy access
            id_map_[item.id] = func;
        }
    }

    std::shared_ptr<NvmeFunction> GetFunctionById(int id) {
        return id_map_.at(id);
    }

private:
    std::vector<std::shared_ptr<PhysicalDrive>> drives_;
    std::map<int, std::shared_ptr<NvmeFunction>> id_map_;
};
```

## 3. Usage in Test Cases

```cpp
// test_case_example.cpp
void HeavyIoTest(DeviceManager& manager) {
    NvmeAccessor accessor(manager);
    auto nvme = accessor.GetTarget(0); // Get NVMe with ID 0

    // Thread 1: IO Worker
    std::thread io_worker([nvme]() {
        auto snapshot = nvme->GetSnapshot();
        // Use snapshot->id_ns to calculate LBA range
        nvme->SubmitIoCmd(heavy_io_params);
    });

    // Thread 2: Metadata Monitor
    std::thread monitor([nvme]() {
        // Periodically update if something changed (e.g., namespace resize)
        DeviceMetadata latest = FetchFromHardware(nvme);
        nvme->UpdateMetadata(latest);
    });

    io_worker.join();
    monitor.join();
}
```
