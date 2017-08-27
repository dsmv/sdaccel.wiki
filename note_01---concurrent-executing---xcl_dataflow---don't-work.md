# note_01 - concurrent executing - xcl_dataflow - don't work

I used this code:

<code>
__kernel

__attribute__ ((reqd_work_group_size(1,1,1)))
__attribute__ ((xcl_dataflow))

void check_cnt_m2a(
				__global ulong8    *src,
				__global uint16    *pStatus,
				const 	ulong8   expect,
				const 	uint  size
			  )
{

	   ulong8 buffer_in[BUFFER_SIZE];
	   ulong8 buffer_out[BUFFER_SIZE];

	   read_input(src, buffer_in, size);
	   check_data( buffer_in, pStatus, expect, size );

}
</code>

Please notes, I write xcl_dataflow attribute. It is mean that **read_input** and **check_data** functions will be executed at the same time. 

The **buffer_in** array will be realised as FIFO.

I supposed that FIFO can paused data transfer when **check_data** is not ready. 
I also supposed that I can use block size more that buffer_in size. But I mistaked.

This code work correct when buffer size less then buffer_in size. 

**Attention!** There is different results for emulation-cpu and system mode. No errors in emulation-cpu and errors in system mode.  But there is overflow of buffer_in array in emulation-cpu mode.

Conclusion: this code may be used when data size less then buffer_in size.

