# Why Manual Fixes Do Not Work Permanently

---

## Common Attempts

Users often try:

- Disabling Efficiency Mode in Task Manager  
- Editing the Windows Registry  
- Changing Group Policy settings  
- Modifying Power Plan configurations  

These approaches may work temporarily.

---

## Why Windows Re-Enables It

Windows may restore Efficiency Mode when:

- A process is classified as background  
- Battery saving policies activate  
- System heuristics detect low-priority activity  
- Windows updates reset policy behavior  

Because the feature operates at the OS scheduling layer, permanent manual disabling is unreliable.

---

## Continuous Monitoring Is Required

To consistently prevent unwanted throttling:

- Process states must be monitored continuously  
- Policy reactivation must be detected  
- Scheduling priority must be restored instantly  

EffOff was designed specifically around this continuous monitoring approach.