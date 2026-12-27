cmake_minimum_required(VERSION 3.16)
project(port)


if(INCLUDE_AUDIO)

    add_subdirectory(base/id3lib)

endif()



if(INCLUDE_UNAC)

    add_subdirectory(base/unac)

endif()


if(${DESKTOP_AMBIENT} AND ${INCLUDE_GPU})

   add_subdirectory(graphics3d/glad)
   if(NOT ${FREEBSD_BASELINE_BUILD})
      add_subdirectory(graphics3d/ktx)
   endif()


endif()

