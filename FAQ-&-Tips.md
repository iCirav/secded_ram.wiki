# FAQ & Tips

**Q:** Can I change RAM depth?  
**A:** Yes, modify the `RAM_DEPTH` parameter at instantiation.  

**Q:** Can this be synthesized for ASIC?  
**A:** Yes, it is fully synthesizable.  

**Q:** Can I expand to 32-bit data?  
**A:** The current ECC logic supports 8 and 16-bit words. 32-bit expansion requires updating ECC logic.

**Tip:** Always verify ECC functionality using testbenches before FPGA synthesis.
