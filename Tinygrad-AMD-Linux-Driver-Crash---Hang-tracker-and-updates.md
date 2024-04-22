# Tracker on issues reported via [7900xtx crash repo](https://github.com/geohot/7900xtx) and the Tinygrad Discord

## Updated April 4/22/2024

Issue | Reported By | Date | Status
-- | -- | -- | --
[Memory Leak](https://discord.com/channels/1068976834382925865/1068976834928193609/1224128609501970432) | gnif | 4/1  | Known issue in ROCm 6.0.2 fixed in ROCm 6.1. 
[Docker page fault](https://discord.com/channels/1068976834382925865/1069001075828469790/1223384914884431973) | TinyCorp Discord | 3/29 | Known issue in ROCm 6.0.2 fixed in ROCm 6.1. 
[GPU Hang / No Reset](https://github.com/geohot/7900xtx/tree/master/crash) | TinyCorp Discord | 3/23 – 3/26 | Consistent full chip reset in ROCm 6.1. Implementing per-engine / queue reset in upcoming ROCm 6.1.1.
ResNet MES=3 Error | TinyCorp Discord | 3/20 | Reproduced on internal system and remote TinyBox. Fix in upcoming ROCm 6.1.1

-----------------
