## Hardware hashing routine
The following pseudocode is the PnkBstrB routine that creates the hashes of the disk drive(s) and adapter addresses.
```
  *(_DWORD *)driveIdx = 0;
  do
  {
    driveIdx_cpy = *(_DWORD *)driveIdx;
    physicalDrive = (const char *)xor_physicaldrive_d(&temp_buffer_used_in_responses);// \\.\PhysicalDrive%d
    pb_vsnprintf(&lpFileName, 0x3FFu, physicalDrive, driveIdx_cpy);
    fn_CreateFile ^= (unsigned int)func_xor_key;
    hDeviceRet = ((int (__stdcall *)(char *, unsigned int, signed int, _DWORD, signed int, _DWORD, _DWORD))((unsigned int)func_xor_key ^ fn_CreateFile))(
                   &lpFileName,
                   0xC0000000,                  // dwDesiredAccess
                   3,                           // dwShareMode = FILE_SHARE_READ | FILE_SHARE_WRITE
                   0,                           // lpSecurityAttributes = NULL
                   3,                           // dwCreationDisposition = CREATE_NEW | CREATE_ALWAYS
                   0,                           // dwFlagsAndAttributes = NULL
                   0);                          // hTemplateFile = NULL
    fn_CreateFile ^= (unsigned int)func_xor_key;
    hDevice = hDeviceRet;
    if ( hDeviceRet == -1 )
      goto increment_drive_idx_lbl;
    outsize = 0;
    memset(&spq, 0, 12u);
    spq = 0;
    v123 = 0;
    fn_DeviceIoControl ^= (unsigned int)func_xor_key;
    bRet = ((int (__stdcall *)(int, signed int, STORAGE_PROPERTY_QUERY **, signed int, _STORAGE_DESCRIPTOR_HEADER *, signed int, int *, _DWORD, int *, int))((unsigned int)func_xor_key ^ fn_DeviceIoControl))(
             hDevice,
             0x2D1400,                          // dwIOControlCode = IOCTL_STORAGE_QUERY_PROPERTY
             &spq,
             12,
             &sdh,
             2048,
             &outsize,                          // lpSecurityAttributes
             0,
             dwFlagsAndAttributes,
             hTemplateFile);
    fn_DeviceIoControl ^= (unsigned int)func_xor_key;
    lpFileName = 0;
    if ( bRet )
    {
      if ( v96 > 0 && v96 < 0x7D0 && *((_BYTE *)&sdh.Version + v96) )
      {
        v8 = (char *)&sdh + v96;
        v9 = (const char *)xor_fmt_braket_s(&temp_buffer_used_in_responses);// [%s]
        pb_vsnprintf(&lpFileName, 0x3FFu, v9, v8);
        v10 = 0;
        if ( lpFileName )
        {
          do
            ++v10;
          while ( *(&lpFileName + v10) );
        }
        v11 = v10 - 2;
        if ( (unsigned __int8)v11 > 8u )
          v11 = 9;
        v90 = v11 + 48;
        if ( v93 )
        {
          v12 = (char *)&sdh + v93;
          v13 = (const char *)xor_fmt_braket_s(&temp_buffer_used_in_responses);// [%s]
          pb_vsnprintf_lencheck(&lpFileName, 1023, v13, v12);
        }
        if ( v94 )
        {
          v14 = (char *)&sdh + v94;
          v15 = (const char *)xor_fmt_braket_s(&temp_buffer_used_in_responses);// [%s]
          pb_vsnprintf_lencheck(&lpFileName, 1023, v15, v14);
        }
        if ( v95 )
        {
          v16 = (char *)&sdh + v95;
          v17 = (const char *)xor_fmt_braket_s(&temp_buffer_used_in_responses);// [%s]
          pb_vsnprintf_lencheck(&lpFileName, 1023, v17, v16);
        }
        v18 = *(_DWORD *)v97;
        v19 = (const char *)xor_fmt_bracket_x(&temp_buffer_used_in_responses);// [%x]
        pb_vsnprintf_lencheck(&lpFileName, 1023, v19, v18);
        idx = 0;
        if ( lpFileName )
        {
          do
            ++idx;
          while ( *(&lpFileName + idx) );
        }
        pb_md5_calls((int)&v111, &lpFileName, idx, 999998999); // note 9999... is the md5 hash modifier
        physc_drive_data_hash = pb_unk_hex_check(&v111);
        fmt = (const char *)xor_fmt_s2(&temp_buffer_used_in_responses);// %s
        pb_vsnprintf(&lpFileName, 0x3E8u, fmt, physc_drive_data_hash);
        _strlwr(&lpFileName);
      }
      else
      {
        v90 = 'a';
      }
    }
    else
    {
      v90 = 'b';
    }
    if ( !lpFileName )
    {
      memset(&lpFileName, 48, 0x20u);
      v118 = 0;
    }
    v117 = v90;
    lpFileName = 's';                           // s = S.M.A.R.T.?
    v23 = (const char *)xor_fmt_s(&temp_buffer_used_in_responses);// %s
    pb_vsnprintf_lencheck(&recvbuf, 1000, v23, &lpFileName);
    outsize = 0;
    lpFileName = 0;
    memset(&v82, 0, 0x18u);
    hTemplateFile = 0;
    dwFlagsAndAttributes = &outsize;
    fn_DeviceIoControl ^= (unsigned int)func_xor_key;
    smart_get_version_ret = ((int (__stdcall *)(int, signed int, _DWORD, _DWORD, char *, signed int))((unsigned int)func_xor_key ^ fn_DeviceIoControl))(
                              hDevice,
                              0x74080,          // SMART_GET_VERSION 
                              0,
                              0,
                              &v82,
                              24);
    fn_DeviceIoControl ^= (unsigned int)func_xor_key;
    if ( !smart_get_version_ret )
    {
      v90 = 'a';
LABEL_50:
      if ( lpFileName || (memset(&lpFileName, 48, 0x20u), v118 = 0, *(_DWORD *)driveIdx <= 0) )
      {
        v117 = v90;
        lpFileName = 't';
        fmt_s = (const char *)xor_fmt_s(&temp_buffer_used_in_responses);// %s
        pb_vsnprintf_lencheck(&recvbuf, 1000, fmt_s, &lpFileName);
      }
      goto close_device_lbl;
    }
    if ( v83 >= 1u && v84 & 4 )
    {
      memset(&v124, 0, 0x21u);
      v90 = 16 * (driveIdx[0] & 1 | 0xFA);
      v130 = 16 * (driveIdx[0] & 1 | 0xFA);
      v125 = -40;
      v126 = 1;
      v127 = 1;
      v128 = 79;
      v129 = -62;
      v131 = -80;
      v132 = driveIdx[0];
      memset(&v99, 0, 0x11u);
      fn_DeviceIoControl ^= (unsigned int)func_xor_key;
      dfp_send_drive_command_ret = ((int (__stdcall *)(int, signed int, int *, signed int, char *, signed int, int *, _DWORD))((unsigned int)func_xor_key ^ fn_DeviceIoControl))(
                                     hDevice,
                                     0x7C084,   // DFP_SEND_DRIVE_COMMAND
                                     &v124,
                                     32,
                                     &v99,
                                     16,
                                     &outsize,
                                     0);
      fn_DeviceIoControl ^= (unsigned int)func_xor_key;
      if ( dfp_send_drive_command_ret )
      {
        memset(&v124, 0, 0x21u);
        memset(&v99, 0, 0x211u);
        v130 = v90;
        v132 = driveIdx[0];
        v124 = 512;
        v126 = 1;
        v127 = 1;
        v131 = -20;
        fn_DeviceIoControl ^= (unsigned int)func_xor_key;
        dfp_recv_ret = ((int (__stdcall *)(int, signed int, int *, signed int, char *, signed int, int *, _DWORD))((unsigned int)func_xor_key ^ fn_DeviceIoControl))(
                         hDevice,
                         0x7C088,               // DFP_RECEIVE_DRIVE_DATA
                         &v124,
                         32,
                         &v99,
                         528,
                         &outsize,
                         0);
        fn_DeviceIoControl ^= (unsigned int)func_xor_key;
        if ( dfp_recv_ret )
        {
          pb_strncpy_like_func(v120, &v100, 20);
          if ( v120[0] )
          {
            v27 = 0;
            do
              ++v27;
            while ( v120[v27] );
            v90 = v27;
            if ( (char)v27 > 9 )
              v90 = 9;
            v90 += 48;
            pb_strncpy_like_func(&v119, &v102, '(');
            pb_strncpy_like_func(&v121, &v101, 8);
            v28 = (const char *)xor_fmt_sss(&temp_buffer_used_in_responses);
            pb_vsnprintf(&lpFileName, 0x3FFu, v28, v120, &v119, &v121);
            v29 = 0;
            if ( lpFileName )
            {
              do
                ++v29;
              while ( *(&lpFileName + v29) );
            }
            pb_md5_calls((int)&v115, &lpFileName, v29, 999998998); // note 9999... is the md5 modifier
            v30 = pb_unk_hex_check(&v115);
            v31 = (const char *)xor_fmt_s2(&temp_buffer_used_in_responses);
            pb_vsnprintf(&lpFileName, 0x3E8u, v31, v30);
            _strlwr(&lpFileName);
          }
          else
          {
            v90 = 'd';
          }
        }
        else
        {
          v90 = 'c';
        }
      }
      else
      {
        v90 = 'b';
      }
      goto LABEL_50;
    }
close_device_lbl:
    fn_CloseHandle = (int (__stdcall *)(_DWORD))((unsigned int)func_xor_key ^ (unsigned int)fn_CloseHandle);
    fn_CloseHandle(hDevice);
    fn_CloseHandle = (int (__stdcall *)(_DWORD))((unsigned int)func_xor_key ^ (unsigned int)fn_CloseHandle);
increment_drive_idx_lbl:
    ++*(_DWORD *)driveIdx;
  }
  while ( *(_DWORD *)driveIdx < 16 );
  v33 = 0;
  if ( recvbuf )
  {
    do
      ++v33;
    while ( *(&recvbuf + v33) );
  }
  if ( lpBuffer == v33 )
  {
    memset(&lpFileName, 48, 0x20u);
    v118 = 0;
    lpFileName = 's';
    v117 = 'f';
    v34 = (const char *)xor_fmt_s(&temp_buffer_used_in_responses);// %s
    pb_vsnprintf_lencheck(&recvbuf, 1000, v34, &lpFileName);// add to return buffer
  }
  outsize = 0;
  *(_DWORD *)driveIdx = 0;
  if ( recvbuf )
  {
    do
      ++*(_DWORD *)driveIdx;
    while ( *(&recvbuf + *(_DWORD *)driveIdx) );
  }
  fn_GetAdaptersInfo = (int (__stdcall *)(_DWORD, _DWORD))((unsigned int)func_xor_key ^ (unsigned int)fn_GetAdaptersInfo);
  lpSigsBaseAddr_orAdapterInfo = 10240;
  dwRetVal = fn_GetAdaptersInfo(&pAdapterInfo, &lpSigsBaseAddr_orAdapterInfo);
  fn_GetAdaptersInfo = (int (__stdcall *)(_DWORD, _DWORD))((unsigned int)func_xor_key ^ (unsigned int)fn_GetAdaptersInfo);
  if ( dwRetVal )
  {
    outsize = 1;
  }
  else
  {
    adaptInfo = &pAdapterInfo;
    do
    {
      if ( adaptInfo->AddressLength )           // if we have adapters....
      {
        v112 = 0;
        v37 = adaptInfo->AddressLength;
        if ( (signed int)v37 > 0 )
        {
          lpBuffer = -(signed int)adaptInfo;
          hDevice = (int)adaptInfo->Address;
          do
          {
            v38 = lpBuffer + hDevice - 403 < (signed int)v37 ? '-' : ' ';
            addr_octet = *(_BYTE *)hDevice;
            x_c_fmt = (const char *)xor_fmt_xc(&temp_buffer_used_in_responses);// %x%c
            pb_vsnprintf_lencheck(&v112, 1024, x_c_fmt, addr_octet, v38);
            v37 = adaptInfo->AddressLength;
            ++hDevice;
          }
          while ( lpBuffer + hDevice - 404 < (signed int)v37 );
        }
        pb_md5_calls((int)&v115, (char *)adaptInfo->Address, adaptInfo->AddressLength, 88883333); // note 8888... is the md5 modifier
        v41 = pb_unk_hex_check(&v115);
        strcpy(&v112, (const char *)v41);
        _strlwr(&v112);
        v112 = 'm';
        v42 = adaptInfo->AddressLength;
        if ( v42 >= 9 )
          LOBYTE(v42) = 9;
        v113 = v42 + 0x30;
        v43 = (const char *)xor_fmt_s(&temp_buffer_used_in_responses);// %s
        pb_vsnprintf_lencheck(&recvbuf, 1000, v43, &v112);
      }
      adaptInfo = adaptInfo->Next;
    }
    while ( adaptInfo );
  }
  v44 = 0;
  if ( recvbuf )
  {
    do
      ++v44;
    while ( *(&recvbuf + v44) );
  }
  if ( *(_DWORD *)driveIdx == v44 )
  {
    memset(&v112, 48, 0x20u);
    v114 = 0;
    v112 = 109;
    if ( fn_GetAdaptersInfo )
      v113 = 2 * (outsize == 0) + 100;
    else
      v113 = 99;
    v45 = (const char *)xor_fmt_s(&temp_buffer_used_in_responses);// %s
    pb_vsnprintf_lencheck(&recvbuf, 1000, v45, &v112);
  }
  v79 = &recvbuf;
  v78 = byte_4286E8;
LABEL_82:
  strcpy(v78, v79);
  if ( dword_428DB4[2] )
  {
    v46 = 0;
    if ( recvbuf )
    {
      do
        ++v46;
      while ( *(&recvbuf + v46) );
    }
    recvbuf_plus_two[v46] = 'v';
    *(&recvbuf + v46) = ' ';
    *(&recvbuf_plus_one + v46) = 'V';
    _ltoa(dword_428DB4[2], &recvbuf_plus_three[v46], 10);
    dword_428DB4[2] = 0;
  }
  v47 = 0;
  if ( recvbuf )
  {
    do
      ++v47;
    while ( *(&recvbuf + v47) );
  }
send_buf_to_client:
  pb_encrypt_for_client(&recvbuf, v47 + 1); // send it back to the client (response to qh command)
q_jmp:
  dw_qc_null = 0;
}
```