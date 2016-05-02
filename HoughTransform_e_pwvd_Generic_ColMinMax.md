%close all;
clear all;
tic
Fs=8000;
NoofSamples=1024;
FFTsize=2*NoofSamples;
NoofFFTCores=1024;
%FreqinOneBin=Fs/FFTsize;
A=1.0;
RampaSayisi=2;
complex_signal=1;
% For dongusu ile degistirilecekler
SNR_dB=-5; %dB;
fc=Fs/4;
alpha=15:5:60;
theta=90-alpha; %alpha; %90-alpha;
%BW=FreqinOneBin*32;

mintheta=min(theta);
maxtheta=max(theta);
lengththeta = length(theta);
thresh = 0.30;  % Threshold for Wigner Image.

SignalType_Normal=0;
SignalType_NoiseOnly=1;
SignalType_9dB=2;
SignalType=SignalType_NoiseOnly;

MidSampleType_Intpo=0;
MidSampleType_Ups=1;
MidSampleType=MidSampleType_Intpo;

ThrType_Image=0;
ThrType_Column=1;%ThrType_Column secilirse HoughTransType nin Modified veya classic olusuna gore otomatik olarakMinMax veye Max atanır
ThrType=ThrType_Image; %Modified ile ColMax yapmaya gerek yok. Cunku ColMax'ta sadece pozitifler kalıyor.

STFT_WVD_Multiply=0; % 0 veya 1 olabilir. 0=Sadece WVD, 1=STFT*WVD

HoughType_ClassicHough=0;
HoughType_ModifiedHough=1;
HoughTransType=HoughType_ClassicHough;%Modified ile ColMax yapmaya gerek yok. Cunku ColMax'ta sadece pozitifler kalıyor.

if SignalType==SignalType_NoiseOnly
    sigNum_Range= 1:1;
    SNR_dB_Range=-100:-1:-100;
    TopFolderStr='D:\Tez_mat_dosyalari\FMCW_NOISEONLY';
elseif SignalType==SignalType_9dB
    sigNum_Range = 1:lengththeta;
    SNR_dB_Range=9:3:9;
    TopFolderStr='D:\Tez_mat_dosyalari\FMCW_9dB';
elseif SignalType==SignalType_Normal
    sigNum_Range = 1:lengththeta;
    SNR_dB_Range=-3:-1:-13;
    TopFolderStr='D:\Tez_mat_dosyalari\FMCW';
end

if MidSampleType==MidSampleType_Intpo
    MidSampleStr='INTPO';
elseif MidSampleType==MidSampleType_Ups
    MidSampleStr='UPS';
end

ThrType_ColumnMax=1;
ThrType_ColumnMinMax=2;
if ThrType==ThrType_Image
    ThrStr='IMGTH';
elseif HoughTransType==HoughType_ClassicHough
    ThrType=ThrType_ColumnMax;
    ThrStr='COLTH';
elseif HoughTransType==HoughType_ModifiedHough
    ThrType=ThrType_ColumnMinMax;
    ThrStr='COLTHMINMAX';
end

if HoughTransType==HoughType_ModifiedHough
    HoughTransStr='MWHT';
elseif HoughTransType==HoughType_ClassicHough
    HoughTransStr='WHT';
end

%%
disp('Creating Hough Transform Space');
for sigNum = sigNum_Range
	%Sinyalin chirp degerine gore klasorun ilk isminin belirlenmesi
%     if MidSampleType==MidSampleType_Intpo
%         txt0 = ['D:\Tez_mat_dosyalari\FMCW_WDS_INTPO\WD_S',num2str(theta(sigNum)),'_100\SNR_'];
%         if ThrType==ThrType_Image
%             txt3 = ['D:\Tez_mat_dosyalari\FMCW_WHTS_INTPO_IMGTH\WHT_S',num2str(theta(sigNum)),'_100\SNR_'];
%         elseif ThrType==ThrType_Column
%             txt3 = ['D:\Tez_mat_dosyalari\FMCW_WHTS_INTPO_COLTH\WHT_S',num2str(theta(sigNum)),'_100\SNR_'];
%         end
%     elseif MidSampleType==MidSampleType_Ups
%         txt0 = ['D:\Tez_mat_dosyalari\FMCW_NOISEONLY_WDS_UPS\WD_S',num2str(theta(sigNum)),'_100\SNR_'];
%         if ThrType==ThrType_Image
%             txt3 = ['D:\Tez_mat_dosyalari\FMCW_NOISEONLY_WHTS_UPS_IMGTH\MWHT_S',num2str(theta(sigNum)),'_100\SNR_'];
%         elseif ThrType==ThrType_Column
%             txt3 = ['D:\Tez_mat_dosyalari\FMCW_NOISEONLY_WHTS_UPS_COLTH\MWHT_S',num2str(theta(sigNum)),'_100\SNR_'];
%         end
%     end
    txt0 = [TopFolderStr, '_WDS_', MidSampleStr, '\WD_S',num2str(theta(sigNum)),'_100\SNR_'];
    txt3 = [TopFolderStr, '_', HoughTransStr, 'S_', MidSampleStr, '_', ThrStr, '\', HoughTransStr, '_S', num2str(theta(sigNum)),'_100\SNR_'];

    for SNR_dB=SNR_dB_Range
        toc
        % Klasorun ilk ismine sinyalin SNR_dB degerine gore ek yapilmasi
        txtReadFolder = [txt0 num2str(SNR_dB) 'dB'];
		txtWriteFolder = [txt3 num2str(SNR_dB) 'dB'];
        mkdir(txtWriteFolder);
		dWD = dir(txtReadFolder);
		ltWD = length(dWD);
		
        for rnloopidx=3:ltWD % From 3 onwards to avoid directories
			disp([HoughTransStr, ' Generation for Signum:' num2str(sigNum) ' SNR_dB:' num2str(SNR_dB) ' rnloopidx:' num2str(rnloopidx)]);
			% Reading the test signal
			txt2 = [txtReadFolder '\' dWD(rnloopidx).name];
			load(txt2)

            %% Hough donusumu oncesi WVD imgesine threshold islemi yapiliyor
            if MidSampleType==MidSampleType_Intpo
                real_S2x=real_Sintpo;
            elseif MidSampleType==MidSampleType_Ups
                real_S2x=real_Sups;
            end
            %abs_Sups_trimmed=real_S2x;

            if ThrType==ThrType_Image
                %Asagisi WD imgesinde imgesel threshold icin. Trim oncesi yapilirsa 0.30 iyi
                real_S2x_imgmax=max(max(real_S2x));
                real_S2x_imgthp=real_S2x_imgmax*thresh;
                %real_S2x_imgthresholded=real_S2x;
                %idx_lowerthan_imgthp=real_S2x<real_S2x_imgthp;
                %real_S2x_imgthresholded(idx_lowerthan_imgthp)=0;
            elseif ThrType==ThrType_ColumnMax
                %Asagisi WD imgesinde sutunsal thresold icin. Boylece her sutunda belli degerler kaliyor. 
                real_S2x_colmax=max(real_S2x); %Her sutunun kendi max degeri bulunuyor
%                 %real_S2x_colthp=real_S2x_colmax; % 0.98; ile carpiliyordu artık sadece max deger alınıyor
%                 S2x_colthresholded=real_S2x;
%                 for colidx=1:NoofFFTCores
%                     S2x_colthresholded(real_S2x(:,colidx)<real_S2x_colmax(colidx),colidx)=0;
%                     % ilerleme-2'de abs degil sadece pozitifler idi.
%                     %S2x_colthresholded(abs(real_S2x(:,colidx))<real_S2x_colthp(colidx),colidx)=0;
%                     %%abs'nin etkisi olmamisti cunku asagida "if SCFHT_I(idxrow,idxcol)>0" ifadesi vardı.
%                 end
            elseif ThrType==ThrType_ColumnMinMax
                real_S2x_colmin=min(real_S2x); %Her sutunun kendi min degeri bulunuyor
                real_S2x_colmax=max(real_S2x); %Her sutunun kendi max degeri bulunuyor
%                 %real_S2x_colthp=real_S2x_colmax; % 0.98; ile carpiliyordu artık sadece max deger alınıyor
%                 S2x_colthresholded=real_S2x;
%                 for colidx=1:NoofFFTCores
%                     for rowidxforthr=1:FFTsize/2
%                         if S2x_colthresholded(rowidxforthr,colidx)<real_S2x_colmax(colidx)
%                             if S2x_colthresholded(rowidxforthr,colidx)>real_S2x_colmin(colidx)
%                                 S2x_colthresholded(rowidxforthr,colidx)=0;
%                             end
%                         end
%                     end
%                 end                
            end
            
            %% Hough Donusumune baslaniyor
            %1. Reading image
            if ThrType==ThrType_Image
                SCFHT_I_du =(real_S2x(1:FFTsize/2,:));% Bu kullanılırsa 180-theta ve 360-theta cizdirilmeli
            elseif (ThrType==ThrType_ColumnMax) || (ThrType==ThrType_ColumnMinMax)
                SCFHT_I_du=(real_S2x(1:FFTsize/2,:));% Bu kullanılırsa 180-theta ve 360-theta cizdirilmeli
            end
            SCFHT_I=SCFHT_I_du; %Sakın flip yapma yoksa colthreshol satırları karısabilir
            %SCFHT_I =flipud(SCFHT_I_du); % asagidan yukari yerine yukaridan asagiya egriler kullanılacak
            %Sakın flip yapma yoksa colthreshold satırları karısabilir
            
            %2. Find all the require information for the transformatin. the 'maxrho' is used to find the size of the Hough Matrix
            [SCFHT_sy, SCFHT_sx]=size(SCFHT_I);
            SCFHT_maxrho = round(sqrt(SCFHT_sy^2 + SCFHT_sx^2));
            
            %3. Preallocate memory for the Hough Matrix. The resolution for both rho and theta are set to one.
            SCFHT_theta_start=mintheta-5; %0; %-85;%degree
            SCFHT_theta_end=maxtheta+5; %359; %-5;%degree
            SCFHT_theta_step=1;%degree
            SCFHT_theta_offset=0; %90;%degree
            %SCFHT_theta_axis = 90+rad2deg(-pi/2:pi/180:pi/2-pi/180);
            SCFHT_theta_axis = SCFHT_theta_start:SCFHT_theta_step:SCFHT_theta_end;
            SCFHT_rho_axis = -SCFHT_maxrho:SCFHT_maxrho-1;

            SCFHT_HM = zeros(2*SCFHT_maxrho,length(SCFHT_theta_axis));
            %4. Performing Hough Transform. Notice the accumulator is located in the inner for loop.
            if ThrType==ThrType_Image % image thresholding
                for idxcol=1:SCFHT_sx
                    for idxrow=1:SCFHT_sy
                        if SCFHT_I(idxrow,idxcol)>=real_S2x_imgthp % positive image thresholding
                            SCFHT_cnt2 = 1;
                            for SCFHT_theta = SCFHT_theta_axis %-pi/2:pi/180:pi/2-pi/180
                                SCFHT_rho = round(idxcol*cos(deg2rad(SCFHT_theta)) + idxrow*sin(deg2rad(SCFHT_theta)));
                                SCFHT_HM(SCFHT_rho+SCFHT_maxrho,SCFHT_cnt2) = SCFHT_HM(SCFHT_rho+SCFHT_maxrho,SCFHT_cnt2) + 1;
                                SCFHT_cnt2 = SCFHT_cnt2 + 1; %Theta nin bir sonraki cozunurluk adimi icin array indexi
                            end
                        elseif HoughTransType==HoughType_ModifiedHough
                            if SCFHT_I(idxrow,idxcol)<=(-real_S2x_imgthp) % negative image thresholding
                                SCFHT_cnt2 = 1;
                                for SCFHT_theta = SCFHT_theta_axis %-pi/2:pi/180:pi/2-pi/180
                                    SCFHT_rho = round(idxcol*cos(deg2rad(SCFHT_theta)) + idxrow*sin(deg2rad(SCFHT_theta)));
                                    SCFHT_HM(SCFHT_rho+SCFHT_maxrho,SCFHT_cnt2) = SCFHT_HM(SCFHT_rho+SCFHT_maxrho,SCFHT_cnt2) - 1;
                                    SCFHT_cnt2 = SCFHT_cnt2 + 1; %Theta nin bir sonraki cozunurluk adimi icin array indexi
                                end
                            end
                        end
                    end
                end
            elseif ThrType==ThrType_ColumnMax %column thresholding
                for idxcol=1:SCFHT_sx
                    for idxrow=1:SCFHT_sy
                        if SCFHT_I(idxrow,idxcol)>=real_S2x_colmax(idxcol) % positive column thresholding
                            SCFHT_cnt2 = 1;
                            for SCFHT_theta = SCFHT_theta_axis %-pi/2:pi/180:pi/2-pi/180
                                SCFHT_rho = round(idxcol*cos(deg2rad(SCFHT_theta)) + idxrow*sin(deg2rad(SCFHT_theta)));
                                SCFHT_HM(SCFHT_rho+SCFHT_maxrho,SCFHT_cnt2) = SCFHT_HM(SCFHT_rho+SCFHT_maxrho,SCFHT_cnt2) + 1;
                                SCFHT_cnt2 = SCFHT_cnt2 + 1; %Theta nin bir sonraki cozunurluk adimi icin array indexi
                            end
                        end
                    end
                end
            elseif ThrType==ThrType_ColumnMinMax
                for idxcol=1:SCFHT_sx
                    for idxrow=1:SCFHT_sy
                        if real_S2x_colmax(idxcol)>=0 % pozitif ise positive column thresholding yapılacak
                            if SCFHT_I(idxrow,idxcol)>=real_S2x_colmax(idxcol) % positive column thresholding
                                SCFHT_cnt2 = 1;
                                for SCFHT_theta = SCFHT_theta_axis %-pi/2:pi/180:pi/2-pi/180
                                    SCFHT_rho = round(idxcol*cos(deg2rad(SCFHT_theta)) + idxrow*sin(deg2rad(SCFHT_theta)));
                                    SCFHT_HM(SCFHT_rho+SCFHT_maxrho,SCFHT_cnt2) = SCFHT_HM(SCFHT_rho+SCFHT_maxrho,SCFHT_cnt2) + 1;
                                    SCFHT_cnt2 = SCFHT_cnt2 + 1; %Theta nin bir sonraki cozunurluk adimi icin array indexi
                                end
                            end
                        end
                        if real_S2x_colmin(idxcol)<0 % negatif ise negative column thresholding yapılacak
                            if SCFHT_I(idxrow,idxcol)<=real_S2x_colmin(idxcol) % negative column thresholding
                                SCFHT_cnt2 = 1;
                                for SCFHT_theta = SCFHT_theta_axis %-pi/2:pi/180:pi/2-pi/180
                                    SCFHT_rho = round(idxcol*cos(deg2rad(SCFHT_theta)) + idxrow*sin(deg2rad(SCFHT_theta)));
                                    SCFHT_HM(SCFHT_rho+SCFHT_maxrho,SCFHT_cnt2) = SCFHT_HM(SCFHT_rho+SCFHT_maxrho,SCFHT_cnt2) - 1;
                                    SCFHT_cnt2 = SCFHT_cnt2 + 1; %Theta nin bir sonraki cozunurluk adimi icin array indexi
                                end
                            end
                        end
                    end
                end
            end
            %%
            txt4 = [txtWriteFolder '\' dWD(rnloopidx).name];
            save(txt4,'SCFHT_HM','SCFHT_theta_axis','SCFHT_rho_axis');
        end
    end
end
